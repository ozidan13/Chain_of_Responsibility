# SET412 Chain of Responsibility


---

# Agenda

*   Intent
*   Problem
*   Solution
*   Structure
*   Case Study
*   Implementation

---

# Intent

*   Chain of Responsibility is a behavioral design pattern that lets you pass requests along a chain of handlers.
*   Upon receiving a request, each handler decides either to process the request or to pass it to the next handler in the chain.

---

# Intent

*(Illustration Description: A cartoon depiction of a "bucket brigade." A line of people are passing buckets of water from a source to a fire. This represents requests (buckets) being passed along a chain of handlers (people) to reach a destination or solve a problem.)*

---

# Problem

*   Online ordering system requires controlled access
*   Only authenticated users can create orders
*   Admin users must have full access to all orders
*   Access checks must be performed sequentially
*   If authentication fails, no further checks are needed

*(Diagram Description: A flow chart showing a "Request" entering a cloud labeled "Authentication + Authorization". Inside the cloud, there are decision points. If successful (Green smiley face), it moves to "Ordering". If failed (Red sad face), it drops out.)*

---

# Problem

*   Additional sequential checks added over time:
    *   Input data validation/sanitization
    *   Blocking repeated failed login attempts (brute-force protection)
    *   Returning cached results for repeated identical requests.
*   System becomes filled with multiple layered checks
*   Logic becomes harder to manage, extend, or reorganize

---

# Problem

*(Diagram Description: The diagram illustrates the complexity of the problem. A "Request" enters a large cloud labeled "Authentication + Authorization + Validation + Caching + ...". Inside the cloud is a tangled mess of decision diamonds (checks) connected in a complex graph. The output leads to "Ordering System" if successful (Green smiley face), or drops down to a failure state (Red sad face) if any check fails.)*

---

# Solution

*   Convert each behavior/check into a stand-alone handler object
*   Each handler class contains a single method to process the request
*   The request and its data are passed as method arguments
*   Handlers are linked together to form a processing chain
*   Each handler holds a reference to the next handler
*   After processing, a handler may pass the request to the next one

---

# Solution: Real Analogy

**Chain of Responsibility**

*(Diagram Description: A linear flow diagram representing the chain.)*

**[Request]** --> **[Handler]** --> **[Handler]** --> **[Handler]** --> **[Ordering System]**

*   Between each handler, there is a connection.
*   Each Handler has two potential outcomes:
    1.  Forward to the next Handler (Green arrow/smiley face).
    2.  Stop and drop the request (Red arrow pointing down/sad face).

---

# Solution

*   Request flows through the chain until all handlers have processed it
*   A handler may stop the chain by choosing not to forward the request
*   In the ordering system example:
    *   Each handler performs its check (auth, validation, rate-limit, caching)
    *   Handlers forward the request only if conditions are met

---

# Real-World Analogy

*(Comic Strip Description: Three panels illustrating a tech support chain.)*

1.  **Panel 1:** A user holding a phone says, "Hello, I need some tech support." An automated machine/tape recorder responds, "Press 1, if..." (Initial automated handler).
2.  **Panel 2:** The user is connected to a room full of level 1 support agents. One agent asks, "Have you tried turning it off and on again?" (Intermediate handler).
3.  **Panel 3:** The user is passed to a technical expert sitting at a computer setup. The expert says, "Ok, here's where you can download some drivers." (Final handler).

---

# Structure

*(UML Class Diagram Description)*

*   **Client**: Interacts with `Handler`.
*   **Handler** (`<<interface>>`):
    *   `+ setNext(h: Handler)`
    *   `+ handle(request)`
*   **BaseHandler** (implements `Handler`):
    *   `- next: Handler`
    *   `+ setNext(h: Handler)`
    *   `+ handle(request)`
    *   *Note logic:*
        ```java
        if (next != null)
          next.handle(request)
        ```
*   **ConcreteHandlers** (inherits from `BaseHandler`):
    *   `...`
    *   `+ handle(request)`
    *   *Note logic:*
        ```java
        if (canHandle(request)) {
          // ...
        } else {
          parent::handle(request)
        }
        ```

*   **Client Code Snippet in Diagram:**
    ```java
    h1 = new HandlerA()
    h2 = new HandlerB()
    h3 = new HandlerC()
    h1.setNext(h2)
    h2.setNext(h3)
    // ...
    h1.handle(request)
    ```

---

# Case Study

*(UML Diagram Description for Login System)*

*   **Handler** (Abstract Class)
    *   `- next: Handler`
    *   `+ setNext(next: Handler): Handler`
    *   `+ handle(request: LoginRequest)`

*   **LoginRequest** (Data Class)
    *   `+ username: string`
    *   `+ password: string`

*   **Concrete Handlers** (Inherit from Handler):
    1.  **EmptyFieldHandler**
        *   `+ process(request: LoginRequest): bool`
    2.  **LengthCheckHandler**
        *   `+ process(request: LoginRequest): bool`
    3.  **FormatHandler**
        *   `+ process(request: LoginRequest): bool`
    4.  **LoginHandler**
        *   `+ process(request: LoginRequest): bool`

---

# 1. Implement BaseHandler

```java
public abstract class Handler {
    private Handler next;
    
    public Handler setNext(Handler next) {
        this.next = next;
        return next;
    }

    public final void handle(LoginRequest request) {
        if (process(request)) {
            if (next != null) next.handle(request);
        }
    }

    protected abstract boolean process(LoginRequest request);
}
```

---

# 2. Implement Handler 1

```java
public class EmptyFieldHandler extends Handler {
    @Override
    protected boolean process(LoginRequest request) {
        if (request.username.isEmpty() || request.password.isEmpty()) {
            JOptionPane.showMessageDialog(null,
                "Username and password cannot be empty.");
            return false;
        }
        return true;
    }
}
```

---

# 3. Implement Handler 2

```java
import javax.swing.*;

public class LengthCheckHandler extends Handler {
    @Override
    protected boolean process(LoginRequest request) {
        if (request.password.length() < 6) {
            JOptionPane.showMessageDialog(null,
                "Password must be at least 6 characters.");
            return false;
        }
        return true;
    }
}
```

---

# 4. Implement Handler 3

```java
import javax.swing.*;

public class FormatHandler extends Handler {
    @Override
    protected boolean process(LoginRequest request) {
        if (!request.username.contains("@")) {
            JOptionPane.showMessageDialog(null,
                "Please enter a valid email address.");
            return false; 
        }
        return true;
    } 
}
```

---

# 5. Implement Handler 4

```java
import javax.swing.*;

public class LoginHandler extends Handler {
    @Override
    protected boolean process(LoginRequest request) {
        // Simulated logic
        JOptionPane.showMessageDialog(null,
            "Login Successful!\nWelcome, " + request.username);
        return true;
    }
}
```

---

# Implementation-client code

```java
// Build the chain
Handler chain = new EmptyFieldHandler();
chain.setNext(new LengthCheckHandler())
     .setNext(new FormatHandler())
     .setNext(new LoginHandler());
```

---

# Implementation-client code

```java
    loginButton.addActionListener(new ActionListener() {
        @Override
        public void actionPerformed(ActionEvent e) {
            LoginRequest request = new LoginRequest(
                userField.getText(),
                new String(passField.getPassword()));
            chain.handle(request);
        }
    });
}
```

---

# Thanks