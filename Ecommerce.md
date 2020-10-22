# Ecommerce

## В GTM помещаем на необходимые условия:

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>
<script>
    /* очередь ожидания */
    !function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");

    /* track-метод (в данном случае вызывается type='detail', просмотр товара) */
    antc.run('antc.track.ecommerce', 'detail', {});

    /* Также можно передавать массив объектов */
    antc.run('antc.track.ecommerce', 'checkout', [{}, {}]);
</script>
```


## Обозначения полей searchObj:

```
// text - поисковый запрос
```

Пример searchObj:

```
{
	partner: 'mvideo',
	text: 'iPhone 6+',
}
```

### Обозначения полей categoryObj:

```
// category - категория товара (например: Техника/Смартфоны/iPhone)
```

Пример categoryObj:
{
	partner: 'mvideo',
	category: 'Смартфоны/iPhone',
}

### Обозначения полей brandObj:

```
// brand - бренд (например iPhone, Samsung)
```

Пример brandObj:

```
{
	partner: 'mvideo',
	brand: 'iPhone',
}
```

### Обозначения полей productObj:

```
// id - идентификатор или код товара
// name - название товара
// description - описание товара
// brand - бренд (например iPhone, Samsung)
// category - категория товара (например: Техника/Смартфоны/iPhone)
// variant - вариант товара (например: белый)
// image - изображение
// price - цена товара (например: 20.1)
// currency - код валюты по ISO 4217 (например: RUB, USD, EUR)
// availability - доступность (например in-stock, out-of-stock)
```

Пример productObj:

```
{
	partner: 'mvideo',
	id: '12345',
	name: 'iPhone 6+',
	description: 'Очень хороший телефон',
	brand: 'iPhone',
	category: 'Смартфоны/iPhone',
	variant: 'Чёрный',
	image: '',
	currency: 'RUB',
	price: 30000.0,
	availability: 'in-stock'
}
```

Если необходимо отправить информацию по определённому действию по нескольким товаром, 
то можно просто передать массив объектов productObj.

Примеры вызовов по типа действия пользователя:

## Поиск по магазину (type='search')

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>
<script>
	!function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");

	antc.run('antc.track.ecommerce', 'search', {
		partner: 'mvideo',
		text: 'iPhone 6+',
	});
</script>
```

## Посещение каталога (type='category')

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>
<script>
	!function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");

	antc.run('antc.track.ecommerce', 'category', {
		partner: 'mvideo',
		category: 'Смартфоны/iPhone',
	});
</script>
```

## Посещение страницы бренда (type='brand')

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>
<script>
	!function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");

	antc.run('antc.track.ecommerce', 'brand', {
		partner: 'mvideo',
		brand: 'iPhone',
	});
</script>
```

## Страница подробной информации о товаре (type='detail')

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>
<script>
	!function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");

	antc.run('antc.track.ecommerce', 'detail', {
		partner: 'mvideo',
		id: '12345',
		name: 'iPhone 6+',
		description: 'Очень хороший телефон',
		brand: 'iPhone',
		category: 'Смартфоны/iPhone',
		variant: 'Чёрный',
		image: '',
		currency: 'RUB',
		price: 30000.0,
		availability: 'in-stock'
	});
</script>
```

## Добавлении товара в избранное (type='favourite')

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>

<script>
	!function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");
	
	antc.run('antc.track.ecommerce', 'favourite', {
		partner: 'mvideo',
		id: '12345',
		name: 'iPhone 6+',
		brand: 'iPhone',
		category: 'Смартфоны/iPhone',
		variant: 'Чёрный',
		currency: 'RUB',
		price: 30000.0
	});
</script>
```

## Добавлении товара в корзину (type='add')

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>

<script>
	!function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");
	
	antc.run('antc.track.ecommerce', 'add', {
		partner: 'mvideo',
		id: '12345',
		name: 'iPhone 6+',
		brand: 'iPhone',
		category: 'Смартфоны/iPhone',
		variant: 'Чёрный',
		currency: 'RUB',
		price: 30000.0
	});
</script>
```

## Начало оформления заказа (type='checkout')

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>

<script>
	!function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");

	antc.run('antc.track.ecommerce', 'checkout', {
		partner: 'mvideo',
		id: '12345',
		name: 'iPhone 6+',
		description: 'Очень хороший телефон',
		brand: 'iPhone',
		category: 'Смартфоны/iPhone',
		variant: 'Чёрный',
		image: '',
		currency: 'RUB',
		price: 30000.0,
		availability: 'in-stock'
	});

	/* Или массивом */
	antc.run('antc.track.ecommerce', 'checkout', [{
		partner: 'mvideo',
		id: '12345',
		name: 'iPhone 6+',
		brand: 'iPhone',
		category: 'Смартфоны/iPhone',
		variant: 'Чёрный',
		currency: 'RUB',
		price: 30000.0
	}, {
		partner: 'mvideo',
		id: '456',
		name: 'Чехол для IPhone 6+',
		brand: 'iPhone',
		category: 'Аксессуары',
		variant: 'Чёрный',
		currency: 'RUB',
		price: 2000.0
	}]);
</script>
```


## Успешное завершение покупки (type='purchase'). Последнее действие заказа!

```
<script async src="https://shopnetic.com/js/embed/loader.js"></script>

<script>
	!function(n,u,t){n[u]||(n[u]={}),n[u][t]||(n[u][t]=function(){n[u].q||(n[u].q=[]),n[u].q.push(arguments)})}(window,"antc","run");

	antc.run('antc.track.ecommerce', 'purchase', {
		partner: 'mvideo',
		id: '12345',
		name: 'iPhone 6+',
		description: 'Очень хороший телефон',
		brand: 'iPhone',
		category: 'Смартфоны/iPhone',
		variant: 'Чёрный',
		image: '',
		currency: 'RUB',
		price: 30000.0,
		availability: 'in-stock'
	});
</script>
```
