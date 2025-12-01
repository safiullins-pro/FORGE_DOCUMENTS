# 🚀 QUICK REFERENCE - Master KB

## Архитектура

### Когда использовать что:

| Scenario | Recommendation |
|----------|----------------|
| MVP (< 3 months) | Monolith + React SPA |
| Growing startup (6-12 months) | Monolith + Next.js |
| Series A (50-100 people) | Microservices starting |
| Series B+ (200+ people) | Full microservices |
| Real-time requirements | Event-driven + WebSockets |
| SEO-critical | Next.js with SSR/SSG |
| High scalability needs | Serverless + CDN |
| Complex workflows | Multi-agent AI systems |
| Internal tools | Plain React + backend API |
| Performance critical | Edge computing + CDN |

## Tech Stack @ LOVABLE_GEN_2.0:

```
├─ Architecture: Microservices (10 agents) + Serverless
├─ Frontend: React 18.3 + TypeScript + Tailwind + shadcn/ui
├─ Backend: Lovable Cloud (PostgreSQL + RLS + Redis + Edge Fn)
├─ DevOps: Docker + GitHub Actions + Kubernetes
├─ Quality: Unit + Integration + E2E testing
├─ Security: OWASP + RLS + CORS + Secrets management
├─ Analytics: Event tracking + Metrics + Monitoring
├─ Process: Agile/Scrum methodology
└─ Data: PostgreSQL with proper indexing + caching
```

## AI/ML Stack:

- **LLMs:** Gemini 2.0, Grok, Claude
- **Research:** Perplexity AI
- **Framework:** LangChain patterns
- **Architecture:** Multi-agent (10 agents parallel)
- **Quality:** 8-layer auditor system

## Best Practices Checklist:

### ✅ Code Quality
- [ ] TypeScript strict mode
- [ ] ESLint configured
- [ ] Prettier for formatting
- [ ] Git hooks (pre-commit)
- [ ] Code reviews required

### ✅ Testing
- [ ] Unit tests (50-80%)
- [ ] Integration tests (15-30%)
- [ ] E2E tests (1-5%)
- [ ] Test coverage > 80%
- [ ] CI/CD runs tests

### ✅ Security
- [ ] No hardcoded secrets
- [ ] RLS enabled
- [ ] CORS configured
- [ ] Input validation
- [ ] HTTPS enforced
- [ ] Dependencies updated

### ✅ Performance
- [ ] Code splitting
- [ ] Lazy loading
- [ ] Image optimization
- [ ] Caching strategy
- [ ] CDN usage

### ✅ Monitoring
- [ ] Error tracking
- [ ] Performance metrics
- [ ] User analytics
- [ ] Logging system
- [ ] Alerts configured

---

**Version:** 1.0  
**Last Updated:** 2025-11-24  
**Status:** 🟢 ACTIVE
