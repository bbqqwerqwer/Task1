# Task 1

---

## Technologies

---

* Java 21
* Spring Boot
* Thymeleaf
* Maven



## How to Run

---

1. Run the application:

   ```bash
   mvn clean spring-boot:run
   ```

2. Open in your browser:

   ```
   http://localhost:8080
   ```


## Available Endpoints

---

### 1. Home Page

**Link:** http://localhost:8080

![Home](screenshots/home.png)

---

### 2. Greeting Page

**Link:** http://localhost:8080/greeting

**Parameters:** `name` (optional)

**Examples:**

```
/greeting
/greeting?name=Anakin
```

![Greeting default](screenshots/greeting_default.png)

![Greeting with name](screenshots/greeting_with_name.png)


If the `name` parameter is not provided, the default value `Roman` is used.

