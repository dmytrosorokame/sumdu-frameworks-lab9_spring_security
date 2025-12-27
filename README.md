# Spring Boot Books Application

## Lab 9 - Authentication and Authorization with Spring Security

A web application for managing books catalog with secure access control using Spring Security, role-based restrictions (USER, ADMIN), and email confirmation for registration.

## Technologies

- **Java 17**, **Spring Boot 3.2.0**, **Spring Security**
- **Spring Data JPA / Hibernate**, **Flyway**, **H2 Database**
- **BCrypt** (password hashing), **Thymeleaf** (with Security integration)
- **FreeMarker / Spring Mail** (email confirmation)

## Authentication and Authorization Principles

### Key Concepts

- **Authentication**: Verifying user identity (who are you?)
- **Authorization**: Determining allowed actions (what can you do?)
- **Principal**: Currently logged-in user
- **Granted Authority**: Permission granted to the user (ROLE_USER, ROLE_ADMIN)

### Why Spring Security over Manual Implementation?

| Aspect             | Manual Implementation       | Spring Security                |
| ------------------ | --------------------------- | ------------------------------ |
| Session Management | Complex custom code         | Built-in and configurable      |
| Password Security  | Risk of weak implementation | BCrypt with salt by default    |
| CSRF Protection    | Often forgotten             | Enabled by default             |
| Role Management    | Custom ACL system           | Declarative with annotations   |
| Integration        | Manual Thymeleaf/API work   | Seamless with Spring ecosystem |

## User Model and Roles

### UserEntity

```java
@Entity
@Table(name = "users")
public class UserEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private String password;  // BCrypt hashed

    @Column(nullable = false)
    private String role;  // USER or ADMIN

    @Column(name = "confirmation_code")
    private String confirmationCode;

    @Column(nullable = false)
    private Boolean enabled = false;  // Account activation status
}
```

### Database Schema

```sql
CREATE TABLE IF NOT EXISTS users (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL DEFAULT 'USER',
  first_name VARCHAR(255),
  last_name VARCHAR(255),
  confirmation_code VARCHAR(255),
  enabled BOOLEAN NOT NULL DEFAULT FALSE
);
```

## SecurityConfig Configuration

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                // Static resources - permit all
                .requestMatchers("/css/**", "/js/**", "/images/**").permitAll()
                // Login and registration - permit all
                .requestMatchers("/login", "/register", "/confirm").permitAll()
                // Error pages - permit all
                .requestMatchers("/error", "/403", "/404").permitAll()
                // API endpoints - role-based
                .requestMatchers(HttpMethod.GET, "/api/books/**").hasAnyRole("USER", "ADMIN")
                .requestMatchers("/api/**").hasRole("ADMIN")
                // Books viewing - USER and ADMIN
                .requestMatchers(HttpMethod.GET, "/books/**").hasAnyRole("USER", "ADMIN")
                // Books modification - ADMIN only
                .requestMatchers("/books/add", "/books/edit/**", "/books/delete/**").hasRole("ADMIN")
                // All other requests require authentication
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .usernameParameter("email")
                .defaultSuccessUrl("/books", true)
                .failureUrl("/login?error=true")
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout=true")
                .invalidateHttpSession(true)
                .deleteCookies("JSESSIONID")
                .permitAll()
            )
            .exceptionHandling(ex -> ex
                .accessDeniedPage("/403")
            );

        return http.build();
    }
}
```

## Custom UserDetailsService

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    @Override
    @Transactional(readOnly = true)
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        UserEntity userEntity = userRepository.findByEmail(username)
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));

        String role = userEntity.getRole();
        if (!role.startsWith("ROLE_")) {
            role = "ROLE_" + role;
        }

        return new User(
                userEntity.getEmail(),
                userEntity.getPassword(),
                userEntity.getEnabled(),
                true, true, true,
                Collections.singletonList(new SimpleGrantedAuthority(role))
        );
    }
}
```

## Role-Based Access Control

| Resource              | Guest | USER | ADMIN |
| --------------------- | ----- | ---- | ----- |
| `/login`, `/register` | ✅    | ✅   | ✅    |
| `GET /books`          | ❌    | ✅   | ✅    |
| `POST /books/add`     | ❌    | ❌   | ✅    |
| `DELETE /books/{id}`  | ❌    | ❌   | ✅    |
| `GET /api/books`      | ❌    | ✅   | ✅    |
| `POST /api/books`     | ❌    | ❌   | ✅    |

## UI Elements Based on Role

```html
<!-- Show only for ADMIN -->
<a sec:authorize="hasRole('ADMIN')" th:href="@{/books/add}">Add Book</a>

<!-- Show user info for authenticated users -->
<div sec:authorize="isAuthenticated()" class="user-info">
  <span sec:authentication="name">User</span>
  <span sec:authorize="hasRole('ADMIN')">(Admin)</span>
</div>

<!-- Show login link for anonymous users -->
<a sec:authorize="isAnonymous()" th:href="@{/login}">Login</a>
```

## Screenshots

### Login Form

![Login Form](screenshots/login-form.png)

### Registration Form

![Registration Form](screenshots/register-form.png)

### Registration Confirmation

![Registration Confirmation](screenshots/registration-confirmation.png)

### Books List (USER Role)

![Books User](screenshots/books-user.png)

### Add Book Form (ADMIN Only)

![Add Book Admin](screenshots/add-book-admin.png)

### Comments List

![Comments List](screenshots/comments-list.png)

### 403 Forbidden (Access Denied)

![403 Forbidden](screenshots/403-forbidden.png)

### 404 Not Found

![404 Not Found](screenshots/404-not-found.png)

### Logout

![Logout](screenshots/logout.png)

## Running the Application

```bash
mvn spring-boot:run
```

## Conclusions

### Benefits of Role-Based Access Control

1. **Separation of concerns**: Access rules separated from business logic
2. **Principle of least privilege**: Users get minimum required access
3. **Scalability**: Easy to add new roles and permissions
4. **UI/UX**: Interface adapts automatically to user capabilities

### Why Custom UserDetailsService is Necessary

1. **Database integration**: Load users from application database instead of in-memory
2. **Custom user model**: Map application-specific fields (email, enabled, confirmation code)
3. **Flexible authentication**: Use email instead of username
4. **Account status control**: Check if account is enabled/confirmed before allowing login

### Advantages of Spring Security over Manual Access Control

1. **Comprehensive protection**: Handles authentication, authorization, CSRF, session fixation
2. **Declarative security**: Configure access rules with annotations and fluent API
3. **Password security**: BCrypt hashing with automatic salt generation
4. **Session management**: Built-in session fixation protection
5. **Seamless integration**: Works with Spring MVC, Thymeleaf, REST API
6. **Customizable**: Every component can be replaced or extended
7. **Audit logging**: Easy to track security events with handlers
