# Spring Core Notes

## Topics

1. [Tight Coupling and Loose Coupling](#topic-1-tight-coupling-and-loose-coupling)

---

## Topic 1: Tight Coupling and Loose Coupling

### 1. Introduction

In a Java application, classes work together. When one class needs another class to do its work, the needed class is called a **dependency**.

Example: `LeaveService` needs `EmailNotification` to send a message. So `EmailNotification` is a dependency of `LeaveService`.

### 2. Definitions

- **Coupling:** how strongly one class depends on another class.
- **Tight coupling:** a class depends directly on a specific class and usually creates its object using `new`.
- **Loose coupling:** a class depends on an interface and receives the object from outside.

### 3. Tight Coupling Example

```java
class EmailNotification {
    void sendEmail(String message) {
        System.out.println("EMAIL: " + message);
    }
}

class LeaveService {
    private EmailNotification notification = new EmailNotification();

    void approveLeave() {
        notification.sendEmail("Leave approved");
    }
}
```

**Why is it tightly coupled?**

1. `LeaveService` knows the specific class, `EmailNotification`.
2. `LeaveService` creates the object itself using `new`.

### 4. Problems with Tight Coupling

1. **Hard to change:** to use SMS instead of email, we must edit `LeaveService`.
2. **Risky:** editing working code can create new bugs.
3. **Hard to test:** testing leave approval also sends a real email.
4. **Hard to reuse:** `LeaveService` works only with email.

### 5. How to Achieve Loose Coupling

- **Step 1:** Create an interface (the contract).
- **Step 2:** Create classes that implement the interface.
- **Step 3:** Use the interface type inside the main class.
- **Step 4:** Pass the object from outside through the constructor.

**Important:** an interface alone is not enough. If `new EmailNotification()` is still inside `LeaveService`, we must still edit that class to change it.

### 6. Loose Coupling Example

```java
interface NotificationService {
    void send(String message);
}

class EmailNotification implements NotificationService {
    public void send(String message) {
        System.out.println("EMAIL: " + message);
    }
}

class SmsNotification implements NotificationService {
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

class LeaveService {
    private final NotificationService notification;

    LeaveService(NotificationService notification) {
        this.notification = notification;
    }

    void approveLeave() {
        notification.send("Leave approved");
    }
}

public class App {
    public static void main(String[] args) {
        LeaveService service = new LeaveService(new SmsNotification());
        service.approveLeave();
    }
}
```

**Output:** `SMS: Leave approved`

### 7. Execution Flow

```
main() creates SmsNotification
        ↓
Object is passed to the LeaveService constructor
        ↓
approveLeave() calls notification.send()
        ↓
Java runs send() of the real object (SmsNotification)
```

Java chooses the method from the real object at runtime. This is called **runtime polymorphism**.

### 8. Difference

| Tight Coupling | Loose Coupling |
|---|---|
| Depends on a specific class | Depends on an interface |
| Creates the object itself | Receives the object from outside |
| Hard to change | Easy to change |
| Hard to test | Easy to test |
| Less code | More classes and interfaces |

### 9. Real-World Examples

- **JDBC:** our code uses the `Connection` interface, and the database driver provides the real class.
- **E-commerce:** `OrderService` can use card or UPI payment.
- **Daily life:** a USB port works with any USB device. It is not made for only one.

### 10. Advantages and Limitation of Loose Coupling

**Advantages:** easy to change, test, reuse and maintain.

**Limitation:** it adds more classes and interfaces, so use it only where it is useful.

### 11. Interview Questions

**Q1. What is coupling?**
It is how strongly one class depends on another class.

**Q2. Why is tight coupling a problem?**
A change in one class can force changes in other classes. It also makes testing difficult.

**Q3. How do we achieve loose coupling in Java?**
By using an interface and passing the object from outside.

**Q4. Is an interface alone enough?**
No. If the class still creates the object using `new`, it still depends on the specific class.

**Q5. Can we remove coupling completely?**
No. Classes must work together, so we reduce coupling but cannot remove it.

### 12. Conclusion

Tight coupling makes an application hard to change and test. Loose coupling solves this by using **an interface + an object given from outside**.

**Remaining problem:** `main()` must still create and connect all the objects. In a large application with hundreds of classes, this becomes difficult.

### 13. Next Topic

**Inversion of Control (IoC):** giving the work of creating and connecting objects to a container such as Spring.
