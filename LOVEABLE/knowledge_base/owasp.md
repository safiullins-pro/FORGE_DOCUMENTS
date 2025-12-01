# OWASP Top 10 Security Standards

## Top 10 Vulnerabilities:

### #1 Injection (SQL, NoSQL, Command)
**Проблема:** Вредоносный код в input  
**Решение:** 
- ✅ Use parameterized queries
- ✅ Input validation
- ✅ Escape special characters

### #2 Broken Authentication
**Проблема:** Слабая аутентификация  
**Решение:**
- ✅ Use OAuth, JWT
- ✅ Implement 2FA
- ✅ Password hashing (bcrypt)
- ✅ Session management

### #3 Sensitive Data Exposure
**Проблема:** Утечка данных  
**Решение:**
- ✅ Use HTTPS everywhere
- ✅ Encrypt data at rest
- ✅ No hardcoded secrets
- ✅ Use environment variables

### #4 XML External Entities (XXE)
**Проблема:** XML parsing attacks  
**Решение:**
- ✅ Disable XML entity parsing
- ✅ Use JSON instead

### #5 Broken Access Control
**Проблема:** Неправильные права доступа  
**Решение:**
- ✅ Implement RLS (Row Level Security)
- ✅ Use RBAC (Role-Based Access Control)
- ✅ Validate permissions on every request

### #6 Security Misconfiguration
**Проблема:** Небезопасные настройки  
**Решение:**
- ✅ Use security headers
- ✅ Keep dependencies updated
- ✅ Disable debug mode in production
- ✅ Remove default credentials

### #7 Cross-Site Scripting (XSS)
**Проблема:** Вредоносный JavaScript  
**Решение:**
- ✅ Sanitize input
- ✅ Use Content Security Policy
- ✅ Escape output
- ✅ Use React (auto-escapes)

### #8 Insecure Deserialization
**Проблема:** Вредоносные объекты  
**Решение:**
- ✅ Validate deserialized data
- ✅ Use safe libraries
- ✅ Implement integrity checks

### #9 Using Components with Known Vulnerabilities
**Проблема:** Устаревшие библиотеки  
**Решение:**
- ✅ Regular dependency updates
- ✅ Security scanning (npm audit)
- ✅ Use Dependabot

### #10 Insufficient Logging & Monitoring
**Проблема:** Не видим атаки  
**Решение:**
- ✅ Log security events
- ✅ Monitor for attacks
- ✅ Set up alerts
- ✅ Regular security audits


## @ Lovable Cloud Security:

### Row Level Security (RLS):
```sql
-- ✅ CORRECT: Using RLS for security
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can see their own orders"
ON orders FOR SELECT
TO authenticated
USING (auth.uid() = user_id);

CREATE POLICY "Users can create orders"
ON orders FOR INSERT
TO authenticated
WITH CHECK (auth.uid() = user_id);
```

### Parameterized Queries:
```typescript
// ✅ CORRECT: Parameterized (safe)
const { data, error } = await supabase
  .from('users')
  .select('*')
  .eq('email', userEmail)  // Parameterized

// ❌ WRONG: String interpolation (unsafe)
// .eq('email', `'${userEmail}'`)  // SQL injection risk!
```

### CORS Configuration:
```typescript
// ✅ CORRECT: Proper CORS
const corsHeaders = {
  'Access-Control-Allow-Origin': 'https://myapp.com',
  'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
  'Access-Control-Max-Age': '86400'
};

export async function handler(req: Request) {
  if (req.method === 'OPTIONS') {
    return new Response(null, { headers: corsHeaders });
  }
  
  // Handle request
  return new Response(JSON.stringify({ ok: true }), {
    headers: corsHeaders
  });
}
```

## Security Auditor @ LOVABLE_GEN_2.0:

**Score:** 0-20 points (CRITICAL)  
**Min Passing:** 18/20  
**Blocks output if fails!**

**Checks:**
- ✅ No hardcoded secrets
- ✅ RLS enabled on tables
- ✅ CORS properly configured
- ✅ Input validation present
- ✅ HTTPS enforced
- ✅ Authentication required

---

**Reference:** Security layer in LOVABLE_GEN_2.0 pipeline
