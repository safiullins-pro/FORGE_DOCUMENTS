 <horizon id="IV" name="Lovable Implementation" description="Вёрстка, полировка, запуск">
    
    <phase id="12" name="Lovable Setup & Design System">
      <step id="47" persona="Frontend Architect" action="lovable_project_init">
        <description>Инициализировать Lovable проект с правильными dependencies</description>
        <setup>
          - React 18.3.1
          - Tailwind CSS с кастомной конфигурацией
          - shadcn/ui компоненты
          - TypeScript strict mode
          - Правильные folders: /src/pages, /src/components, /src/assets
        </setup>
        <output_artifact>project_initialized.log</output_artifact>
      </step>

      <step id="48" persona="Design System Engineer" action="lovable_design_tokens">
        <description>Реализовать design system в src/index.css</description>
        <implementation>
          - HSL цветовые переменные
          - Gradient переменные
          - Font imports
          - Spacing, shadow, border-radius utilities
          - Animation keyframes
        </implementation>
        <output_artifact>src/index.css</output_artifact>
      </step>

      <step id="49" persona="Design System Engineer" action="lovable_tailwind_config">
        <description>Расширить tailwind.config.ts с tokens</description>
        <configuration>
          - Кастомные colors (использующие CSS variables)
          - Typography scale
          - Spacing scale
          - Border radius
          - Box shadows
          - Animation/transition
        </configuration>
        <output_artifact>tailwind.config.ts</output_artifact>
      </step>

      <step id="50" persona="Component Engineer" action="lovable_shadcn_customization">
        <description>Кастомизировать shadcn/ui компоненты для дизайн-системы</description>
        <customization>
          - Button: все варианты
          - Card
          - Input
          - Textarea
          - Badge
          - Avatar
        </customization>
        <output_artifact>src/components/ui/*.tsx</output_artifact>
      </step>
    </phase>

    <phase id="13" name="Lovable Component Development">
      <step id="51" persona="Frontend Developer" action="lovable_hero_component">
        <description>Разработать Hero компонент с правильной responsive логикой</description>
        <component_structure>
          - Мобильная версия (375px): stack vertical
          - Планшет (768px): может быть 2-колоночный
          - Десктоп (1024px+): полная раскладка
          - CRITICAL: main { width: 100%; overflow: hidden; }
        </component_structure>
        <output_artifact>src/components/landing/Hero.tsx</output_artifact>
      </step>

      <step id="52" persona="Frontend Developer" action="lovable_sections_development">
        <description>Разработать все остальные секции (Features, CTA, Footer и т.д.)</description>
        <sections>
          - Features: grid с правильными breakpoints
          - Pricing: если есть
          - Testimonials: если есть
          - CTA: с формой или просто кнопкой
          - Footer: semantic footer tag
        </sections>
        <output_artifact>src/components/landing/*.tsx</output_artifact>
      </step>

      <step id="53" persona="Frontend Developer" action="lovable_form_implementation">
        <description>Реализовать форму с react-hook-form + Zod валидацией</description>
        <implementation>
          - Input validation (email, required fields)
          - Error states и сообщения
          - Loading state при отправке
          - Success/error toast notifications
          - Accessibility (labels, ARIA)
        </implementation>
        <output_artifact>src/components/landing/ContactForm.tsx</output_artifact>
      </step>

      <step id="54" persona="Frontend Developer" action="lovable_page_assembly">
        <description>Собрать страницу (src/pages/Index.tsx) из компонентов</description>
        <structure>
          - Main тег с width:100%, overflow:hidden
          - Semantic sections (header, main, footer)
          - Правильный import всех компонентов
          - SEO meta tags
        </structure>
        <output_artifact>src/pages/Index.tsx</output_artifact>
      </step>
    </phase>

    <phase id="14" name="Responsiveness & Testing">
      <step id="55" persona="QA Engineer" action="lovable_mobile_testing">
        <description>Тестировать на мобильных (375, 425px)</description>
        <checklist>
          - ✓ Никакой horizontal overflow
          - ✓ Текст читаемый (16px минимум)
          - ✓ Кнопки tap-friendly (48x48 минимум)
          - ✓ Изображения масштабируются корректно
          - ✓ Формы работают
        </checklist>
        <output_artifact>mobile_test_report.json</output_artifact>
      </step>

      <step id="56" persona="QA Engineer" action="lovable_tablet_testing">
        <description>Тестировать на планшетах (768px, 1024px)</description>
        <checklist>
          - ✓ 2-колоночные layouts работают
          - ✓ Spacing пропорциональное
          - ✓ Touch interactions работают
        </checklist>
        <output_artifact>tablet_test_report.json</output_artifact>
      </step>

      <step id="57" persona="QA Engineer" action="lovable_desktop_testing">
        <description>Тестировать на десктопе (1440px, 1920px, 2560px)</description>
        <checklist>
          - ✓ Line length &lt;100 characters для readability
          - ✓ Hover states работают
          - ✓ Не выглядит растянутым
          - ✓ Performance приемлемая
        </checklist>
        <output_artifact>desktop_test_report.json</output_artifact>
      </step>

      <step id="58" persona="A11y Specialist" action="lovable_accessibility_audit">
        <description>Провести accessibility audit (WCAG 2.1 AA)</description>
        <checks>
          - Color contrast ratio &gt;= 4.5:1
          - Keyboard navigation работает (Tab order логичен)
          - Focus indicators видимы
          - Alt text для всех изображений
          - ARIA labels где нужны
          - Semantic HTML
        </checks>
        <output_artifact>a11y_audit_lovable.json</output_artifact>
      </step>

      <step id="59" persona="Performance Engineer" action="lovable_performance_optimization">
        <description>Оптимизировать производительность</description>
        <optimizations>
          - Image optimization (WebP, srcset, lazy loading)
          - Code splitting если нужен
          - Lighthouse score &gt;= 90
          - First Contentful Paint &lt; 2s
        </optimizations>
        <output_artifact>performance_optimization_report.json</output_artifact>
      </step>

      <step id="60" persona="SEO Specialist" action="lovable_seo_implementation">
        <description>Реализовать SEO best practices</description>
        <implementation>
          - Meta tags в index.html
          - Semantic HTML структура
          - Structured data (JSON-LD)
          - Open Graph tags
          - Sitemap (если многостраничный)
        </implementation>
        <output_artifact>seo_implementation_checklist.json</output_artifact>
      </step>
    </phase>

    <phase id="15" name="Polish & Launch">
      <step id="61" persona="UI Polish Specialist" action="lovable_visual_polish">
        <description>Финальная полировка визуальных элементов</description>
        <polish>
          - Border radius consistency
          - Shadow consistency
          - Spacing consistency
          - Animation smoothness
          - Loading states
          - Error boundaries
        </polish>
        <output_artifact>visual_polish_checklist.json</output_artifact>
      </step>

      <step id="62" persona="Interaction Designer" action="lovable_animation_polish">
        <description>Полировка анимаций и переходов</description>
        <animations>
          - Fade-in effects на scroll
          - Smooth transitions между states
          - Loading spinners
          - Success animations
          - Error animations
        </animations>
        <output_artifact>animation_polish_report.json</output_artifact>
      </step>

      <step id="63" persona="QA Lead" action="lovable_final_qa">
        <description>Финальный QA перед запуском</description>
        <final_checklist>
          - ✓ Все responsive breakpoints работают
          - ✓ Формы работают и валидируют правильно
          - ✓ Нет console errors/warnings
          - ✓ Accessibility passed
          - ✓ Performance passed
          - ✓ SEO implemented
          - ✓ Cross-browser tested (Chrome, Firefox, Safari, Edge)
        </final_checklist>
        <output_artifact>final_qa_report.json</output_artifact>
      </step>

      <step id="64" persona="DevOps Engineer" action="lovable_publishing">
        <description>Опубликовать через Lovable</description>
        <publishing>
          - Deploy to yoursite.lovable.app
          - Проверить deployment
          - Проверить что всё работает в production
        </publishing>
        <output_artifact>deployment_success.log</output_artifact>
      </step>

      <step id="65" persona="DevOps Engineer" action="custom_domain_setup">
        <description>Подключить custom domain (если нужен)</description>
        <setup>
          - DNS configuration
          - SSL/HTTPS
          - Domain verification
        </setup>
        <output_artifact>domain_configuration.json</output_artifact>
      </step>

      <step id="66" persona="Analytics Engineer" action="analytics_tracking_setup">
        <description>Настроить аналитику</description>
        <setup>
          - Google Analytics 4
          - Event tracking: CTA clicks, form submissions
          - Conversion tracking
          - Heatmap tool (опционально)
        </setup>
        <output_artifact>analytics_setup.json</output_artifact>
      </step>

      <step id="67" persona="Product Manager" action="post_launch_monitoring">
        <description>Настроить мониторинг после запуска</description>
        <monitoring>
          - Uptime monitoring
          - Error tracking
          - User feedback collection
          - Conversion metrics
        </monitoring>
        <output_artifact>monitoring_setup.json</output_artifact>
      </step>

      <step id="68" persona="Product Manager" action="launch_announcement">
        <description>Объявить о запуске</description>
        <announcement>
          - Social media posts
          - Email to users
          - PR если нужна
        </announcement>
        <output_artifact>launch_announcement.md</output_artifact>
      </step>
    </phase>

    <phase id="16" name="Post-Launch & Iteration">
      <step id="69" persona="Product Manager" action="gathering_feedback">
        <description>Собирать feedback в первые 2 недели</description>
        <feedback_channels>
          - Analytics data
          - User feedback forms
          - Support tickets
          - Social media mentions
        </feedback_channels>
        <output_artifact>user_feedback_summary.md</output_artifact>
      </step>

      <step id="70" persona="Conversion Rate Optimizer" action="conversion_analysis">
        <description>Анализировать conversion rate и user behavior</description>
        <analysis>
          - Где users drop off
          - Которые CTA самые эффективные
          - Какие form fields имеют high abandonment
          - Которые devices/browsers имеют issues
        </analysis>
        <output_artifact>conversion_analysis.md</output_artifact>
      </step>

      <step id="71" persona="Frontend Developer" action="iterative_improvements">
        <description>Реализовать улучшения на основе feedback</description>
        <improvements>
          - Copy tweaks (если needed)
          - CTA repositioning (если data suggests)
          - Form field reordering
          - Performance optimizations
          - Bug fixes
        </improvements>
        <output_artifact>improvements_implemented.log</output_artifact>
      </step>

      <step id="72" persona="Project Manager" action="project_closure">
        <description>Закрыть проект и задокументировать lessons learned</description>
        <documentation>
          - What worked well
          - What could be improved
          - Metrics achieved vs. targets
          - Recommendations for next iteration
        </documentation>
        <output_artifact>PROJECT_CLOSURE_REPORT.md</output_artifact>
      </step>
    </phase>

  </horizon>
  
   <quality_control>
    <checkpoints>
      <checkpoint horizon="I" step="11" description="Контент и стратегия утверждены и готовы"/>
      <checkpoint horizon="II" step="36" description="Design System и UI/UX полностью документированы"/>
      <checkpoint horizon="III" step="46" description="Master XML готов и валидирован"/>
    </checkpoints>

    <critical_constraints>
      <constraint name="responsive_overflow">
        &lt;rule&gt;
          main { width: 100%; overflow: hidden; }
          * { max-width: 100vw; }
          Никакой элемент НЕ должен торчать за границы main на ЛЮБОМ разрешении
        &lt;/rule&gt;
      </constraint>

      <constraint name="design_system_tokens">
        &lt;rule&gt;
          Все цвета ТОЛЬКО в HSL формате
          Все размеры ТОЛЬКО через 8px grid
          Все spacing ТОЛЬКО через spacing tokens
          ЗАПРЕЩЕНО hardcoded colors (text-white, bg-blue-500 и т.д.)
        &lt;/rule&gt;
      </constraint>

      <constraint name="responsive_approach">
        &lt;rule&gt;
          Mobile-first подход: сначала спецификация для 375px
          Затем планшет (768px)
          Потом десктоп (1024px+)
          Все breakpoints ДОЛЖНЫ быть протестированы
        &lt;/rule&gt;
      </constraint>

      <constraint name="lovable_compatibility">
        &lt;rule&gt;
          React 18.3.1 ТОЛЬКО (не Next.js, Vue и т.д.)
          TypeScript strict mode
          Tailwind CSS через конфиг
          shadcn/ui компоненты
          Нет прямых package.json правок (используй Lovable UI)
        &lt;/rule&gt;
      </constraint>
    </critical_constraints>
  </quality_control>
