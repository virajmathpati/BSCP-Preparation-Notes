# Insecure Deserialization

**Serialization:**

> Converting data from a programming language into something that can be stored into a database on transmitted across a network.
> 

**Why is serialization used?**

- Inter-process communication: Transfer complex data between processes.
- File storage: Write complex objects to files.
- Database storage: Store object data.
- Network communication: Transfer objects between application components or through API calls.

**Serialization vs deserialization**

![image.png](Insecure%20Deserialization/image.png)

**Deserialization:**

The process of returning the serialized data back into something a programming language can understand.

Found in Java, PHP, Python, Ruby, C#, etc... Developers tend to trust serialized data because it is not simple to manipulate, therefore the developer does understand the risks.

What **is insecure deserialization?**

user-controllable data is deserialized by a website. This potentially enables an attacker to manipulate serialized objects in order to pass harmful data into the application code.

**How does insecure deserialization arise?**

1. Deserializing untrusted user input – Applications deserialize data controlled or manipulated by attackers.
2. Ineffective validation and sanitization – Developers validate data after deserialization, but the attack may already have occurred.
3. Trusting binary serialized data – Developers assume binary data is difficult to read or manipulate, but attackers can still exploit it.
4. Large dependency ecosystem – Libraries and their dependencies expose a large pool of classes and methods that attackers may instantiate.
5. Unexpected method invocation – Malicious objects can trigger methods that developers did not expect to be called.
6. Method chaining – Attackers can chain unexpected method calls to pass malicious data to a dangerous sink.

### **How to identify insecure deserialization?**

1. **PHP serialization format**
    
    ```jsx
    Original PHP object:
    
    $user->name = "carlos";
    $user->isLoggedIn = true;
    
    Serialized representation:
    
    O:4:"User":2:{s:4:"name":s:6:"carlos";s:10:"isLoggedIn":b:1;}
    
    ```
    
    | Component | Meaning |
    | --- | --- |
    | `O:4:"User"` | Object with the 4-character class name `User` |
    | `2` | Object has 2 attributes |
    | `s:4:"name"` | First attribute key: 4-character string `name` |
    | `s:6:"carlos"` | First attribute value: 6-character string `carlos` |
    | `s:10:"isLoggedIn"` | Second attribute key: 10-character string `isLoggedIn` |
    | `b:1` | Second attribute value: Boolean `true` |
2. **Java Serialization Format**
    - `java.io.Serializable`: Interface that allows implementing classes to be serialized and deserialized.
    - `readObject()`: Method used to read and deserialize data from an `InputStream`.
    
    Java serialized objects begin with the same bytes:
    
    | Format | Signature |
    | --- | --- |
    | Hexadecimal | `ac ed` |
    | Base64 | `rO0` |

**Modifying Data Types**

- An attacker can modify serialized object attributes before sending them to the server.
- The serialized object must remain valid.
- During deserialization, the server creates an object containing the modified attribute values.
- If modified attributes control authorization, this can lead to privilege escalation.

**FLOW:** Cookie → Decode → Modify attribute → Re-encode → Deserialize → Privilege escalation.

Vulnerable Code Block

```jsx
$user = unserialize($_COOKIE);

if ($user->isAdmin === true) {
				// allow access to admin interface
}
```

Original serialized object:

```jsx
O:4:"User":2:{s:8:"username";s:6:"carlos";s:7:"isAdmin";b:0;}
```

Modified serialized object:

```jsx
O:4:"User":2:{s:8:"username";s:6:"carlos";s:7:"isAdmin";b:1;}
```

**Modifying Data Types**

- Attackers can modify both attribute values and their data types.
- PHP is particularly vulnerable because of its loose comparison operator (`==`).
- Deserialization preserves data types, which can create dangerous logic flaws.

**Vulnerable Code**

```jsx
$login = unserialize($_COOKIE);

if ($login['password'] == $password) {
    // log in successfully
}
```

Original serialized object

```jsx
O:4:"User":2:{s:8:"username";s:6:"wiener";s:12:"access_token";s:32:"xdlo9xpqa934nvbzs2kaahueq7jrpjvb";}
```

Modified serialized object

```jsx
O:4:"User":2:{s:8:"username";s:13:"administrator";s:12:"access_token";i:0;}
```

Changes made:

| Attribute | Original | Modified |
| --- | --- | --- |
| `username` | `wiener` | `administrator` |
| Username length | `s:6:` | `s:13:` |
| `access_token` type | `s:` (String) | `i:` (Integer) |
| `access_token` value | Random token | `0` |

### Magic Methods & Arbitrary Object Injection

**Magic methods:**

- Methods automatically invoked when a specific event occurs; no explicit method call required.
- Commonly identified by double underscores (`__`).
- Example: PHP `__construct()` runs when an object is instantiated.
- Magic methods are not vulnerabilities by themselves.
- They become dangerous when they process attacker-controlled data.

**Arbitrary object injection**

- Serialized data may allow an attacker to specify a different object class.
- Deserialization methods typically do not verify whether the object is the expected class.
- Any available serializable class may potentially be instantiated.
- The unexpected object may trigger dangerous behavior through its magic methods.
- An application exception may occur after the malicious object has already been instantiated.

![image.png](Insecure%20Deserialization/image%201.png)

### Gadget Chains in Insecure Deserialization

**What is a gadget?**

- A gadget is an existing code snippet that helps an attacker achieve a particular goal.
- A single gadget may not be harmful by itself.
- It can pass attacker-controlled data to another gadget.

**what is gadget chain?**

- Multiple existing gadgets connected through method invocations.
- The chain eventually passes attacker-controlled data to a dangerous sink gadget.
- The attacker controls the data, not the chain's code.
- A magic method invoked during deserialization can start the chain. This is called the kick-off gadget.

![Insecure Deserialization Attack Workflow Mindmap.png](Insecure%20Deserialization/Insecure_Deserialization_Attack_Workflow_Mindmap.png)
