# Показ контента

## URL размещения
Придумываем и резервируем URL, где будет размещаться весь рекламный контент.

Все Click-In тизеры будут вести на эту страницу, подставляя id контента в строку запроса.

`https://www.example.com/sponsored?id=1`

В таком случае интеграционный скрипт автоматически считывает параметр id из строки запроса и подгружает нужный контент.

Если необходимо использовать ЧПУ, то id контента и необходимые параметры будет подставлены в указанные места ЧПУ при генерации ссылки.

`https://www.example.com/sponsored/:id:/:slug:/`

В таком случае идентификатор нужно добавить в код размещения в ключ story при генерации шаблона на сервере, чтобы интеграционный скрипт знал, какой контент подгружать (см. далее "Код размещения").

## Шаблон страницы
Создаём общий шаблон страницы для рекламного контента и добавляем идентификаторы к блокам заголовка, текста и рекламной маркировки:

```
<img id="antc__recommend-logo">
<span id="antc__recommend-text">Рекомендовано Adnetic</span>

<h1 id="antc__content-title">Заголовок</h1>
<div id="antc__content-text">Текст</div>

<span id="antc__recommend-text-2">Рекомендовано Adnetic</span>
```

Вид шаблона, представленный выше, является только примером. Шаблон вашей страницы должен быть сделан по аналогии с другими контентными страницами на сайте.

Страница является рекламной, следовательно в этом шаблоне убираются все остальные рекламные блоки. Редакционные материалы могут остаться.

## Код размещения
Добавляем загрузчик, если он не был добавлен ранее (см. раздел Добавление площадки):

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>
<script>!(function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})})(window,"antc","run");</script>
```

Добавляем в шаблон страницы код размещения:

```
<script>
    antc.run("antc.story.add", {
        // story: :id:,
        // где :id: - идентификатор контента при интеграции с ЧПУ
        title: "antc__content-title",
        text: "antc__content-text",
        recommend: [{
            logo: "antc__recommend-logo",
            text: "antc__recommend-text"
        },{
            logo: "antc__recommend-logo-2",
            text: "antc__recommend-text-2"
        }]
    });
</script>
```

## Server-Side (Backend) интеграция
Чтобы полученную страницу можно было правильно расшарить в социальных сетях (с отображением краткой информации) и чтобы страница могла быть проиндексирована поисковыми роботами, необходимо произвести простую Server-Side интеграцию.

`GET https://shopnetic.com/api/rtb/story/:id:`

Внутри - самый обычный JSON со всеми необходимыми данными для og:тегов: title, description, image.

Далее заполняем og:теги полученными данными:

```
<title>{title} - example.com</title>
<meta name="description" content="{description}">

<meta property="og:title" content="{title}">
<meta property="og:description" content="{description}">
<meta property="og:image" content="{image}">
```

## Итоговый вид интеграции
В большинстве случаев при интеграции контента мы используем вот такой готовый код для шаблона. В него входит минимальная стилизация и эффект «загрузчика» для текста, чтобы пользователь не видел пустую белую страницу.

```
<div class="antc__recommend-top">
	<img id="antc__recommend-logo" alt=""> <span id="antc__recommend-text"></span>
</div>
<h1 id="antc__content-title"></h1>
<div id="antc__content-text">
    <div class="antc__text-placeholder"></div>
    <div class="antc__text-placeholder"></div>
    <div class="antc__text-placeholder"></div>
    <div class="antc__text-placeholder"></div>
    <div class="antc__text-placeholder"></div>
</div>
<div class="antc__recommend-bottom">
	<img id="antc__recommend-logo-2" alt=""> <span id="antc__recommend-text-2"></span>
</div>

<style>
    .antc__recommend-top,
    .antc__recommend-bottom {display: table-row;}
    #antc__recommend-logo,
    #antc__recommend-logo-2 {display: table-cell; width: 50px; height: 50px; margin-right: 10px; border-radius: 50%;}
    #antc__recommend-text,
    #antc__recommend-text-2 {display: table-cell; vertical-align: middle;}

    .antc__text-placeholder              {margin: 10px 0 !important; height: 15px; background-color: #e8e8e8;}
    .antc__text-placeholder:first-child  {margin-top: 0 !important;}
    .antc__text-placeholder:nth-child(4) {width: 80%;}
    .antc__text-placeholder:nth-child(5) {width: 70%;}
</style>

<script>
    antc.run("antc.story.add", {
        // story: :id:,
        // где :id: - идентификатор контента при интеграции с ЧПУ
        title: "antc__content-title",
        text: "antc__content-text",
        recommend: [{
            logo: "antc__recommend-logo",
            text: "antc__recommend-text"
        },{
            logo: "antc__recommend-logo-2",
            text: "antc__recommend-text-2"
        }]
    });
</script>
```