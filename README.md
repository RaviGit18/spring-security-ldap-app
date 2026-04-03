# Spring Security LDAP App

A demonstration application showcasing Spring Security integration with LDAP for enterprise authentication.

## Overview

This application demonstrates LDAP-based authentication using Spring Security, providing enterprise-grade user authentication capabilities. It shows how to integrate with existing LDAP directories for centralized user management.

## Features

- LDAP-based authentication
- User search and authentication
- Group-based authorization
- LDAP connection pooling
- Custom user details mapping
- Embedded LDAP server for testing
- LDAP directory browser
- Group membership validation
- Password policy enforcement

## Technology Stack

- **Spring Boot 2.2.1**
- **Spring Security LDAP** - LDAP authentication
- **Spring Web** - REST API framework
- **UnboundID LDAP SDK** - LDAP operations
- **Spring LDAP Core** - LDAP template
- **Spring Security Test** - Security testing utilities

## Configuration

### Application Properties
```properties
server.port=8084
spring.application.name=spring-security-ldap-app

# LDAP Configuration
spring.ldap.urls=ldap://localhost:389
spring.ldap.base=dc=example,dc=com
spring.ldap.username=cn=admin,dc=example,dc=com
spring.ldap.password=admin

# Embedded LDAP for Testing
spring.ldap.embedded.base-dn=dc=example,dc=com
spring.ldap.embedded.credential.username=uid=admin,ou=system
spring.ldap.embedded.credential.password=secret
spring.ldap.embedded.ldif=classpath:test-server.ldif

# Logging
logging.level.org.springframework.security.ldap=DEBUG
logging.level.org.springframework.ldap=DEBUG
```

### LDAP Security Configuration
```java
@Configuration
@EnableWebSecurity
public class LdapSecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/", "/home", "/public/**").permitAll()
                .antMatchers("/admin/**").hasRole("ADMIN")
                .antMatchers("/manager/**").hasRole("MANAGER")
                .antMatchers("/user/**").hasAnyRole("USER", "MANAGER", "ADMIN")
                .anyRequest().authenticated()
                .and()
            .formLogin()
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
                .permitAll()
                .and()
            .logout()
                .logoutSuccessUrl("/login?logout")
                .permitAll()
                .and()
            .exceptionHandling()
                .accessDeniedPage("/access-denied");
    }
    
    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth
            .ldapAuthentication()
                .userDnPatterns("uid={0},ou=people")
                .groupSearchBase("ou=groups")
                .groupSearchFilter("(member={0})")
                .contextSource()
                    .url("ldap://localhost:389/dc=example,dc=com")
                    .and()
                .passwordCompare()
                    .passwordEncoder(new BCryptPasswordEncoder())
                    .passwordAttribute("userPassword");
    }
}
```

## LDAP Directory Structure

### Test LDIF Configuration (test-server.ldif)
```ldif
dn: dc=example,dc=com
objectclass: top
objectclass: domain
objectclass: extensibleObject
dc: example

dn: ou=people,dc=example,dc=com
objectclass: top
objectclass: organizationalUnit
ou: people

dn: ou=groups,dc=example,dc=com
objectclass: top
objectclass: organizationalUnit
ou: groups

# Admin User
dn: uid=admin,ou=people,dc=example,dc=com
objectclass: top
objectclass: person
objectclass: organizationalPerson
objectclass: inetOrgPerson
cn: Admin User
sn: User
uid: admin
userPassword: {bcrypt}$2a$10$N.zmdr9k7uOCQb376NoUnuTJ8iAt6Z5EHsM8lE9P8jskrjPmfXtLa
mail: admin@example.com

# Manager User
dn: uid=manager,ou=people,dc=example,dc=com
objectclass: top
objectclass: person
objectclass: organizationalPerson
objectclass: inetOrgPerson
cn: Manager User
sn: User
uid: manager
userPassword: {bcrypt}$2a$10$N.zmdr9k7uOCQb376NoUnuTJ8iAt6Z5EHsM8lE9P8jskrjPmfXtLa
mail: manager@example.com

# Regular User
dn: uid=user,ou=people,dc=example,dc=com
objectclass: top
objectclass: person
objectclass: organizationalPerson
objectclass: inetOrgPerson
cn: Regular User
sn: User
uid: user
userPassword: {bcrypt}$2a$10$N.zmdr9k7uOCQb376NoUnuTJ8iAt6Z5EHsM8lE9P8jskrjPmfXtLa
mail: user@example.com

# Groups
dn: cn=ADMIN,ou=groups,dc=example,dc=com
objectclass: top
objectclass: groupOfNames
cn: ADMIN
member: uid=admin,ou=people,dc=example,dc=com

dn: cn=MANAGER,ou=groups,dc=example,dc=com
objectclass: top
objectclass: groupOfNames
cn: MANAGER
member: uid=manager,ou=people,dc=example,dc=com

dn: cn=USER,ou=groups,dc=example,dc=com
objectclass: top
objectclass: groupOfNames
cn: USER
member: uid=user,ou=people,dc=example,dc=com
member: uid=manager,ou=people,dc=example,dc=com
```

## API Endpoints

### Public Endpoints

#### Home Page
```http
GET http://localhost:8084/
```

#### Login Page
```http
GET http://localhost:8084/login
```

#### LDAP Directory Browser
```http
GET http://localhost:8084/ldap/browser
```

### User Endpoints (Requires USER, MANAGER, or ADMIN role)

#### User Dashboard
```http
GET http://localhost:8084/user/dashboard
```

#### User Profile
```http
GET http://localhost:8084/user/profile
```

### Manager Endpoints (Requires MANAGER or ADMIN role)

#### Manager Dashboard
```http
GET http://localhost:8084/manager/dashboard
```

#### Team Management
```http
GET http://localhost:8084/manager/team
```

### Admin Endpoints (Requires ADMIN role)

#### Admin Dashboard
```http
GET http://localhost:8084/admin/dashboard
```

#### User Management
```http
GET http://localhost:8084/admin/users
```

#### LDAP Administration
```http
GET http://localhost:8084/admin/ldap
```

## LDAP Operations

### User Search
```java
@Service
public class LdapUserService {
    
    @Autowired
    private LdapTemplate ldapTemplate;
    
    public List<LdapUser> searchUsers(String searchTerm) {
        return ldapTemplate.search(
            query()
                .base("ou=people")
                .attributes("cn", "sn", "mail", "uid")
                .where("objectclass").is("person")
                .and("cn").whitespaceWildcardsLike(searchTerm),
            (ctx) -> LdapUser.builder()
                .uid(ctx.getStringAttribute("uid"))
                .cn(ctx.getStringAttribute("cn"))
                .sn(ctx.getStringAttribute("sn"))
                .mail(ctx.getStringAttribute("mail"))
                .build()
        );
    }
}
```

### Group Membership Check
```java
@Service
public class LdapGroupService {
    
    @Autowired
    private LdapTemplate ldapTemplate;
    
    public boolean isUserInGroup(String username, String groupName) {
        return ldapTemplate.searchForObject(
            query()
                .base("ou=groups")
                .where("objectclass").is("groupOfNames")
                .and("cn").is(groupName)
                .and("member").is("uid=" + username + ",ou=people,dc=example,dc=com"),
            (ctx) -> ctx.getStringAttribute("cn")
        ) != null;
    }
}
```

## Running the Application

### Prerequisites
- Java 8+
- Maven 3.3+

### Development Mode
```bash
mvn spring-boot:run
```

### Production Build
```bash
mvn clean package
java -jar target/spring-security-ldap-app-0.0.1-SNAPSHOT.jar
```

## User Credentials

### Default LDAP Users
- **Admin**: `admin` / `admin` (cn=ADMIN group)
- **Manager**: `manager` / `manager` (cn=MANAGER group)
- **User**: `user` / `user` (cn=USER group)

### Password Encoding
All passwords are encoded using BCrypt. To generate new passwords:
```java
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
String encodedPassword = encoder.encode("plain-text-password");
```

## Advanced LDAP Configuration

### Custom User Details Context Mapper
```java
@Component
public class CustomLdapUserDetailsContextMapper implements UserDetailsContextMapper {
    
    @Override
    public UserDetails mapUserFromContext(DirContextOperations ctx, String username, 
                                        Collection<? extends GrantedAuthority> authorities) {
        List<GrantedAuthority> mappedAuthorities = new ArrayList<>();
        
        // Map LDAP groups to Spring Security roles
        for (GrantedAuthority authority : authorities) {
            String groupName = authority.getAuthority();
            if (groupName.startsWith("cn=")) {
                String role = groupName.substring(3);
                mappedAuthorities.add(new SimpleGrantedAuthority("ROLE_" + role));
            }
        }
        
        return new User(username, "", mappedAuthorities);
    }
    
    @Override
    public void mapUserToContext(UserDetails user, DirContextAdapter ctx) {
        // Implementation for user updates
    }
}
```

### LDAP Connection Pooling
```java
@Configuration
public class LdapConfig {
    
    @Bean
    public LdapContextSource contextSource() {
        LdapContextSource source = new LdapContextSource();
        source.setUrl("ldap://localhost:389");
        source.setBase("dc=example,dc=com");
        source.setUserDn("cn=admin,dc=example,dc=com");
        source.setPassword("admin");
        
        // Connection pooling
        Map<String, Object> baseEnv = new HashMap<>();
        baseEnv.put("com.sun.jndi.ldap.connect.pool", "true");
        baseEnv.put("com.sun.jndi.ldap.connect.pool.protocol", "plain");
        baseEnv.put("com.sun.jndi.ldap.connect.pool.maxsize", "10");
        baseEnv.put("com.sun.jndi.ldap.connect.pool.prefsize", "5");
        baseEnv.put("com.sun.jndi.ldap.connect.pool.timeout", "30000");
        source.setBaseEnvironmentProperties(baseEnv);
        
        return source;
    }
}
```

## Testing

### Unit Tests
```bash
mvn test
```

### LDAP Integration Tests
```java
@SpringBootTest
@ActiveProfiles("test")
public class LdapSecurityTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    public void ldapAuthenticationSuccess() {
        ResponseEntity<String> response = restTemplate.withBasicAuth("user", "user")
            .getForEntity("/user/dashboard", String.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
    }
    
    @Test
    public void ldapAuthenticationFailure() {
        ResponseEntity<String> response = restTemplate.withBasicAuth("user", "wrong")
            .getForEntity("/user/dashboard", String.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.UNAUTHORIZED);
    }
}
```

### LDAP Browser Testing
```bash
# Access LDAP directory browser
curl http://localhost:8084/ldap/browser

# Search for users
curl "http://localhost:8084/ldap/search?term=user"

# Check group membership
curl "http://localhost:8084/ldap/groups/user"
```

## Development Notes

### LDAP Best Practices
1. **Use connection pooling** for performance
2. **Implement proper error handling** for LDAP operations
3. **Secure LDAP connections** with TLS in production
4. **Cache user information** to reduce LDAP queries
5. **Implement proper logging** for security auditing

### Security Considerations
1. **Never store passwords in plain text**
2. **Use secure password encoding** (BCrypt)
3. **Implement proper access controls**
4. **Log authentication attempts**
5. **Use LDAPS** for production environments

### Performance Optimization
```properties
# Connection pooling
spring.ldap.embedded.validation.enabled=false
spring.ldap.embedded.base-dn=dc=example,dc=com

# Caching
spring.cache.type=simple
```

## Monitoring and Logging

### LDAP Operation Logging
```java
@Component
public class LdapAuditLogger {
    
    private static final Logger logger = LoggerFactory.getLogger(LdapAuditLogger.class);
    
    @EventListener
    public void handleAuthenticationSuccess(AuthenticationSuccessEvent event) {
        String username = event.getAuthentication().getName();
        logger.info("LDAP authentication successful for user: {}", username);
    }
    
    @EventListener
    public void handleAuthenticationFailure(AuthenticationFailureBadCredentialsEvent event) {
        String username = event.getAuthentication().getName();
        logger.warn("LDAP authentication failed for user: {}", username);
    }
}
```

### LDAP Health Check
```java
@Component
public class LdapHealthIndicator implements HealthIndicator {
    
    @Autowired
    private LdapTemplate ldapTemplate;
    
    @Override
    public Health health() {
        try {
            ldapTemplate.searchForObject(
                query().where("objectclass").is("domain"),
                (ctx) -> ctx.getStringAttribute("dc")
            );
            return Health.up().withDetail("ldap", "Available").build();
        } catch (Exception e) {
            return Health.down().withDetail("ldap", "Unavailable").withException(e).build();
        }
    }
}
```

## Troubleshooting

### Common Issues

1. **LDAP Connection Failed**
   ```bash
   # Check LDAP server is running
   telnet localhost 389
   
   # Verify connection parameters
   # Check firewall settings
   ```

2. **Authentication Failed**
   ```bash
   # Verify user DN patterns
   # Check password encoding
   # Validate group membership
   ```

3. **Group Membership Not Working**
   ```bash
   # Check group search base
   # Verify group search filter
   # Validate member attributes
   ```

### Debug LDAP Operations
```properties
logging.level.org.springframework.ldap=DEBUG
logging.level.org.springframework.security.ldap=DEBUG
```

## Production Deployment

### External LDAP Configuration
```properties
# Production LDAP Server
spring.ldap.urls=ldaps://ldap.company.com:636
spring.ldap.base=dc=company,dc=com
spring.ldap.username=cn=binduser,ou=service,dc=company,dc=com
spring.ldap.password=${LDAP_BIND_PASSWORD}

# SSL Configuration
spring.ldap.base-environment.java.naming.ldap.factory.socket=org.springframework.ldap.core.support.LdapContextSource$DefaultTlsSocketFactory
spring.ldap.base-environment.com.sun.jndi.ldap.connect.pool.protocol=ssl
```

### Environment Variables
```bash
export LDAP_BIND_PASSWORD=secure-password
export LDAP_URL=ldaps://ldap.company.com:636
export LDAP_BASE=dc=company,dc=com
```

## Dependencies

Key dependencies and their versions:
- Spring Boot Starter Web
- Spring Boot Starter Security
- Spring Boot Starter Data LDAP
- Spring Security LDAP
- UnboundID LDAP SDK
- Spring LDAP Core
- Spring Security Test
