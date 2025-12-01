# Testing Pyramid

## Структура:

```
       ╱╲           E2E Tests (1-5%)
      ╱  ╲          - Full user journeys
     ╱────╲         - Selenium, Cypress, Playwright
    ╱      ╲
   ╱ Integ. ╲       Integration Tests (15-30%)
  ╱──────────╲      - API + Database
 ╱            ╲     - Testing actual services
╱──────────────╲
╱   Unit Tests  ╲    Unit Tests (50-80%)
────────────────     - Functions, components, logic
                     - Jest, Vitest, Mocha
```

## Принципы:

### 1. Unit Tests (50-80%)
- **Что:** Тестируют отдельные функции/компоненты
- **Скорость:** Очень быстрые (< 1ms)
- **Стоимость:** Дешевые в поддержке
- **Когда:** Всегда для бизнес-логики

### 2. Integration Tests (15-30%)
- **Что:** Тестируют взаимодействие компонентов
- **Скорость:** Средние (10-100ms)
- **Стоимость:** Средняя
- **Когда:** Для API + Database

### 3. E2E Tests (1-5%)
- **Что:** Тестируют полные user journeys
- **Скорость:** Медленные (1-10s)
- **Стоимость:** Дорогие (хрупкие)
- **Когда:** Только критичные пути

## Best Practices:

### ✅ DO:
- Write unit tests first (TDD)
- Test business logic thoroughly
- Mock external dependencies
- Use descriptive test names
- Keep tests independent
- Run tests in CI/CD

### ❌ DON'T:
- Test implementation details
- Write flaky tests
- Skip edge cases
- Test framework code
- Couple tests together
- Ignore failing tests

## @ LOVABLE_GEN_2.0:

### Unit Tests:
- ✅ Auditors (8 auditors)
- ✅ Quality Score Calculator
- ✅ KB Manager operations
- ✅ Agent output validation

### Integration Tests:
- ✅ Pipeline stages
- ✅ AI client calls
- ✅ KB + Auditors
- ✅ API endpoints

### E2E Tests:
- ⚠️ Full generation flow
- ⚠️ User input → XML output
- ⚠️ Quality score validation

---

**Reference:** Quality assurance strategy for LOVABLE_GEN_2.0
