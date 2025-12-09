# Resources for Module 1.1: Android System Internals & Performance

## Topic: Understanding the Android Runtime (ART) vs. Dalvik, JIT vs. AOT compilation

### Books

*   **"Android Internals: A Confectioner's Cookbook" by Jonathan Levin**: Глубокое погружение во внутреннее устройство Android. Легально доступна на [Internet Archive](https://archive.org/details/android-internals-a-confectioners-cookbook). (Английский)
*   **"Site Reliability Engineering: How Google Runs Production Systems"**: Принципы надежности и производительности от Google, применимые к Android. Легально доступна на [сайте Google SRE](https://sre.google/books/). (Английский)

### Articles & Courses

*   **Официальная документация Android**: Разделы, посвященные ART, JIT/AOT.
*   **Курс "Android Performance" от Google**: Бесплатный курс по производительности.
*   **Статья "ОПТИМИЗАЦИЯ ПРОИЗВОДИТЕЛЬНОСТИ МОБИЛЬНЫХ ПРИЛОЖЕНИЙ"**: Научная статья с анализом методик оптимизации. [КиберЛенинка](httpss.cyberleninka.ru/article/n/optimizatsiya-proizvoditelnosti-mobilnyh-prilozheniy-strategii-i-luchshie-praktiki). (Русский)

---

## Topic: Java Memory Model, JVM bytecode, and Garbage Collection (GC) mechanisms

### Books

*   **"Java Concurrency in Practice" (Параллельное программирование в Java на практике) - Brian Goetz et al.**: Стандарт для понимания Java Memory Model. Легально доступна на [Ozon.ru](https://www.ozon.ru/product/java-concurrency-na-praktike-getts-brayan-202758223/). (Русский)
*   **"Core Java" (Java. Библиотека профессионала) - Cay S. Horstmann**: Фундаментальная книга с главами по управлению памятью. Легально доступна на [Ozon.ru](https://www.ozon.ru/product/java-biblioteka-professionala-tom-1-osnovy-horstmann-cay-s-999081577/). (Русский)

## Topic: Memory profiling, leak detection (LeakCanary, Profiler), and battery optimization techniques

### Articles & Guides:

#### Профилирование памяти и обнаружение утечек:
*   **Android Profiler:**
    *   [Как профилировать производительность Android-приложений](https://habr.com/ru/articles/443720/) (Habr)
    *   [Инструменты распределения ресурсов в Android: Оптимизация и лучшие практики](https://proglib.io/p/android-resource-allocation-tools-optimization-and-best-practices) (Proglib)
    *   [Утечки памяти в мобильных приложениях: руководство для QA-инженеров](https://habr.com/ru/companies/sberbank/articles/580196/) (Habr)
*   **LeakCanary:**
    *   [Android: LeakCanary — канарейка для поиска утечек памяти](https://habr.com/ru/companies/epam_systems/articles/333796/) (Habr)
    *   [Что под капотом у Leak Canary?](https://habr.com/ru/articles/411333/) (Habr)
    *   [LeakCanary — помощник в поиске утечек памяти](https://habr.com/ru/articles/307004/) (Habr)

#### Оптимизация батареи:
*   [Зарядка подождёт: 10 способов продлить автономность Android-смартфона](https://lifehacker.ru/kak-prodlit-rabotu-android-smartfona/) (Lifehacker)
*   [Как экономить заряд батареи на устройстве Android](https://support.google.com/android/answer/7666270?hl=ru) (Официальная справка Google)