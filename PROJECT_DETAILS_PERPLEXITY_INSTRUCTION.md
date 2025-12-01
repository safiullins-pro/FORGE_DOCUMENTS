# 🔍 Полное руководство для агентов Perplexity: Анализ проектов с JSON файлами

## 📋 Введение

Этот документ содержит **исчерпывающий гайд** для агентов Perplexity по работе с файлами PROJECT_DETAILS.JSON, которые содержат полную структуру проекта с закодированным содержимым файлов.

## 🏗️ Структура PROJECT_DETAILS.JSON

### Основной формат файла:
```json
{
  "project": {
    "name": "название_проекта",
    "type": "directory", 
    "description": "описание проекта",
    "created_at": "2025-09-22T03:00:00Z",
    "children": [
      // массив файлов и директорий
    ]
  }
}
```

### Структура узла файла:
```json
{
  "name": "имя_файла.py",
  "type": "file",
  "content_base64": "закодированное_в_base64_содержимое"
}
```

### Структура узла директории:
```json
{
  "name": "имя_папки",
  "type": "directory", 
  "children": [
    // вложенные файлы и папки
  ]
}
```

## 🛠️ Основные действия для агентов Perplexity

### 1. Поиск файлов в проекте

#### Использование search_files_v2 для поиска:
```
search_files_v2(
    queries=["имя файла", "тип функции", "ключевое слово"],
    file_ids=["id_файла_project_details"],
    retrieval_mode="SEARCH"
)
```

**Примеры поисковых запросов:**
- `["config", "настройки", "конфигурация"]` - поиск конфигурационных файлов
- `["main", "основной", "главный"]` - поиск главных файлов
- `["test", "тест", "testing"]` - поиск тестовых файлов  
- `["api", "service", "client"]` - поиск API и сервисных файлов
- `["utils", "helper", "tool"]` - поиск утилит и вспомогательных файлов

### 2. Чтение содержимого файлов

#### Полное чтение файла:
```
search_files_v2(
    file_ids=["id_проекта"],
    retrieval_mode="READ",
    context_budget="LONG"
)
```

### 3. Анализ структуры проекта

#### Получение общей информации:
```python
def analyze_project_structure(project_json):
    project_data = json.loads(project_json)
    
    def count_items(node):
        stats = {"files": 0, "dirs": 0, "files_with_content": 0}
        if node.get("type") == "file":
            stats["files"] += 1
            if node.get("content_base64"):
                stats["files_with_content"] += 1
        elif node.get("type") == "directory":
            stats["dirs"] += 1
            
        for child in node.get("children", []):
            child_stats = count_items(child)
            for key in stats:
                stats[key] += child_stats[key]
        return stats
    
    return count_items(project_data["project"])
```

## 📁 Типичные структуры проектов

### Python проекты:
- `__init__.py` - модульные файлы
- `main.py` / `app.py` - точки входа
- `config/` - конфигурации
- `tests/` - тесты
- `requirements.txt` - зависимости
- `setup.py` - установка

### Web проекты:
- `index.html` - главная страница
- `src/` - исходный код
- `public/` - статичные файлы
- `package.json` - зависимости Node.js
- `webpack.config.js` - конфигурация сборки

### API проекты:
- `routes/` или `endpoints/` - маршруты
- `models/` - модели данных
- `middleware/` - промежуточные обработчики
- `controllers/` - контроллеры

## 🔍 Техники поиска и анализа

### 1. Поиск по типам файлов:
- **Python**: `["*.py", "python", "class", "def", "import"]`
- **JavaScript**: `["*.js", "function", "const", "let", "export"]`
- **JSON**: `["*.json", "config", "settings", "data"]`
- **Markdown**: `["*.md", "README", "documentation", "docs"]`
- **Shell**: `["*.sh", "bash", "script", "build"]`

### 2. Поиск архитектурных компонентов:
- **Конфигурации**: `["config", "settings", "env", "properties"]`
- **Утилиты**: `["utils", "helpers", "tools", "common"]`
- **Тесты**: `["test", "spec", "__test__", "testing"]`
- **Документация**: `["readme", "docs", "documentation", "guide"]`
- **Скрипты сборки**: `["build", "deploy", "install", "setup"]`

### 3. Поиск функциональности:
- **API**: `["api", "endpoint", "route", "controller"]`
- **База данных**: `["model", "schema", "database", "db"]`
- **Интерфейс**: `["ui", "component", "view", "template"]`
- **Безопасность**: `["auth", "security", "login", "token"]`

## 💡 Расшифровка содержимого файлов

### Декодирование base64:
```python
import base64

def decode_file_content(content_base64):
    try:
        decoded_bytes = base64.b64decode(content_base64)
        return decoded_bytes.decode('utf-8')
    except Exception as e:
        return f"Ошибка декодирования: {e}"

# Использование через execute_python
content = decode_file_content("base64_строка_из_json")
```

### Анализ кода в файлах:
```python
def analyze_code_file(content):
    analysis = {
        "functions": [],
        "classes": [],
        "imports": [],
        "comments": 0
    }
    
    for line in content.split('\n'):
        if line.strip().startswith('def '):
            analysis["functions"].append(line.strip())
        elif line.strip().startswith('class '):
            analysis["classes"].append(line.strip())
        elif 'import ' in line:
            analysis["imports"].append(line.strip())
        elif line.strip().startswith('#'):
            analysis["comments"] += 1
            
    return analysis
```

## 📊 Создание отчетов и документации

### 1. Структурный анализ:
- Подсчет файлов по типам
- Анализ глубины вложенности
- Размер содержимого
- Выявление основных компонентов

### 2. Кодовый анализ:
- Подсчет функций и классов
- Анализ импортов и зависимостей
- Выявление архитектурных паттернов
- Оценка качества кода

### 3. Документационный анализ:
- Наличие README
- Документация API
- Комментарии в коде
- Инструкции по установке

## 🎯 Практические советы

### Эффективный поиск:
1. **Начинайте с общих запросов** - найдите основные компоненты
2. **Уточняйте поиск** - переходите к конкретным файлам
3. **Используйте контекст** - учитывайте найденную информацию в следующих запросах

### Анализ больших проектов:
1. **Поэтапный подход** - анализируйте по компонентам
2. **Приоритизация** - начинайте с ключевых файлов
3. **Группировка** - объединяйте связанные файлы

### Создание артефактов:
1. **Документация структуры** - создавайте файлы .md с описанием
2. **Диаграммы архитектуры** - визуализируйте компоненты
3. **Руководства пользователя** - создавайте инструкции

## 🔧 Примеры команд для типичных задач

### Анализ всего проекта:
```
search_files_v2(
    queries=["структура проекта", "главные файлы", "конфигурация"],
    file_ids=["project_details_id"],
    retrieval_mode="SEARCH", 
    context_budget="LONG"
)
```

### Поиск API эндпоинтов:
```
search_files_v2(
    queries=["api", "route", "endpoint", "controller"],
    file_ids=["project_details_id"],
    retrieval_mode="SEARCH"
)
```

### Анализ конфигураций:
```
search_files_v2(
    queries=["config", "settings", "environment", "параметры"],
    file_ids=["project_details_id"], 
    retrieval_mode="SEARCH"
)
```

### Поиск документации:
```
search_files_v2(
    queries=["readme", "docs", "documentation", "guide", "инструкция"],
    file_ids=["project_details_id"],
    retrieval_mode="SEARCH"
)
```

## 🎪 Создание интерактивных приложений

### Для создания веб-приложений используйте:
```
create_client_app(
    app_name="project-explorer",
    caption="Исследователь структуры проекта",
    agent_instructions="Создай интерактивную панель для навигации по файлам проекта...",
    user_flow="1. Показать дерево файлов 2. Клик для просмотра содержимого 3. Поиск файлов",
    data_json=json.dumps(project_analysis_data)
)
```

## 📈 Создание диаграмм и визуализаций

### Для создания схем архитектуры:
```
create_chart(
    instructions="Создай диаграмму архитектуры проекта на основе структуры файлов",
    data_json=json.dumps(structure_data),
    chart_caption="Архитектура проекта Galaxy System"
)
```

## ⚡ Продвинутые техники

### Рекурсивный поиск зависимостей:
1. Найти все импорты в Python файлах
2. Построить граф зависимостей 
3. Выявить циклические зависимости
4. Определить ключевые модули

### Анализ качества кода:
1. Подсчет строк кода
2. Анализ сложности функций
3. Проверка наличия тестов
4. Оценка покрытия документации

### Создание полной документации:
1. Автоматическое создание README
2. Генерация API документации
3. Создание руководств пользователя
4. Подготовка инструкций по развертыванию

## 🚀 Заключение

Этот гайд предоставляет полный набор инструментов для работы с PROJECT_DETAILS.JSON файлами. Используйте эти техники для:

- **Глубокого анализа** структуры проекта
- **Создания документации** всех уровней  
- **Разработки интерактивных инструментов**
- **Автоматизации** рутинных задач анализа

Помните: PROJECT_DETAILS.JSON содержит **ВСЮ** информацию о проекте - структуру, файлы, содержимое. Используйте этот ресурс максимально эффективно!

---

*Этот документ следует прикладывать к каждому PROJECT_DETAILS.JSON файлу для обеспечения максимально эффективной работы агентов Perplexity с проектной документацией.*
