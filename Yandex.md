## Create a feed files

```bash
php artisan make:feed Yandex -i
```

## Filling the feed
```php
<?php

declare(strict_types=1);

namespace App\Feeds;

use App\Models\Product;
use DragonCode\LaravelFeed\Data\ElementData;
use DragonCode\LaravelFeed\Feeds\Feed;
use DragonCode\LaravelFeed\Feeds\Items\FeedItem;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class YandexFeed extends Feed
{
    public function builder(): Builder
    {
        return Product::query();
    }

    public function root(): ElementData
    {
        return new ElementData('offers');
    }

    public function header(): string
    {
        $date  = now()->toIso8601String();
        $name  = config('app.name');
        $url   = config('app.url');
        $email = config('app.email', 'foo@example.com');

        return <<<XML
<!DOCTYPE yml_catalog SYSTEM "shops.dtd">
<yml_catalog date="$date">
    <shop>
        <name>$name</name>
        <company>$name</company>
        <url>$url</url>
        <platform>$name</platform>
        <email>$email</email>
        <currencies>
            <currency id="RUR" rate="1"/>
        </currencies>
        <categories>
            <category id="41">Домашние майки</category>
            <category id="539">Велосипедки</category>
            <category id="44">Ремни</category>
        </categories>
XML;
    }

    public function footer(): string
    {
        return "\n</shop>\n</yml_catalog>";
    }

    public function filename(): string
    {
        return 'yandex.xml';
    }

    public function item(Model $model): FeedItem
    {
        return new Items\YandexFeedItem($model);
    }
}
```

## Filling the feed item
```php
<?php

declare(strict_types=1);

namespace App\Feeds\Items;

use DragonCode\LaravelFeed\Feeds\Items\FeedItem;

use function route;

/** @property-read \App\Models\Product $model */
class YandexFeedItem extends FeedItem
{
    public function name(): string
    {
        return 'offer';
    }

    public function attributes(): array
    {
        return [
            'id' => $this->model->id,

            'available' => ! empty($this->model->quantity) ? 'true' : 'false',

            'type' => 'vendor.model',
        ];
    }

    public function toArray(): array
    {
        return [
            'url' => route('products.show', $this->model->slug),

            'barcode'     => $this->model->article,
            'name'        => $this->model->title,
            'description' => $this->model->description,

            'delivery' => 'true',
            'price'    => $this->model->price,

            'currencyId' => 'RUR',
            'vendor'     => $this->model->brand,

            'picture' => $this->model->image,
        ];
    }
}
```

## Enabling

Add a link to the feed class in the `config/feeds.php` file:

```php
return [
    'channels' => [
        App\Feeds\YandexFeed::class => (bool) env('FEED_YANDEX_ENABLED', true),
    ],
];
```

After that, run the console command:

```bash
php artisan feed:generate
```

## Result

```xml
<!DOCTYPE yml_catalog SYSTEM "shops.dtd">
<yml_catalog date="2025-08-30T20:39:26+00:00">
    <shop>
        <name>Laravel</name>
        <company>Laravel</company>
        <url>https://example.com</url>
        <platform>Laravel</platform>
        <email>foo@example.com</email>
        <currencies>
            <currency id="RUR" rate="1"/>
        </currencies>
        <categories>
            <category id="41">Домашние майки</category>
            <category id="539">Велосипедки</category>
            <category id="44">Ремни</category>
        </categories>
<offers>
<offer id="1" available="true" type="vendor.model">
  <url>https://example.com/products/ratione-deserunt-eum-qui-quia-eligendi-omnis-praesentium-ipsam</url>
  <barcode>GD-UNDE</barcode>
  <name>Inventore Vero Commodi</name>
  <description>Iusto possimus quos qui qui in. Velit sint aut qui numquam. Itaque quaerat quaerat impedit voluptate consequuntur et molestiae. Ex tempore modi qui.</description>
  <delivery>true</delivery>
  <price>427</price>
  <currencyId>RUR</currencyId>
  <vendor>Rempel PLC</vendor>
  <picture>https://via.placeholder.com/640x480.png/007700?text=sed</picture>
</offer>
<offer id="2" available="true" type="vendor.model">
  <url>https://example.com/products/exercitationem-corrupti-a-consectetur-nisi-maiores-odit</url>
  <barcode>GD-DOLOREMQUE</barcode>
  <name>Ipsam Beatae Corporis</name>
  <description>Est quibusdam molestias cum quod. Voluptas cum distinctio et libero excepturi consequatur. Dignissimos repellat eius voluptatem veritatis voluptatibus quis vitae.</description>
  <delivery>true</delivery>
  <price>242</price>
  <currencyId>RUR</currencyId>
  <vendor>Bosco Inc</vendor>
  <picture>https://via.placeholder.com/640x480.png/00ff55?text=molestias</picture>
</offer>
<offer id="3" available="true" type="vendor.model">
  <url>https://example.com/products/dolorem-dolorem-dolores-repellat-ducimus</url>
  <barcode>GD-MODI</barcode>
  <name>Dicta Vel Nisi</name>
  <description>Dolores ipsa vitae asperiores blanditiis quia nostrum earum. Voluptatem aut et rerum dignissimos aut. Reprehenderit eaque est sed vitae maxime adipisci porro.</description>
  <delivery>true</delivery>
  <price>240</price>
  <currencyId>RUR</currencyId>
  <vendor>Kihn Inc</vendor>
  <picture>https://via.placeholder.com/640x480.png/007733?text=enim</picture>
</offer>
<offer id="4" available="true" type="vendor.model">
  <url>https://example.com/products/sed-commodi-cumque-modi-qui</url>
  <barcode>GD-VOLUPTATIBUS</barcode>
  <name>Qui Expedita Dolores</name>
  <description>Sit vero dolorum et voluptatum et. Odio et cum tempora. Dolor asperiores porro voluptatem est.</description>
  <delivery>true</delivery>
  <price>378</price>
  <currencyId>RUR</currencyId>
  <vendor>Ferry-Lesch</vendor>
  <picture>https://via.placeholder.com/640x480.png/007744?text=veritatis</picture>
</offer>
<offer id="5" available="true" type="vendor.model">
  <url>https://example.com/products/neque-quia-laborum-eius-ipsum-architecto-unde-nobis</url>
  <barcode>GD-MAGNI</barcode>
  <name>Beatae Quas Aut</name>
  <description>Ab et commodi nemo. Aliquam cum debitis molestiae sed tempora mollitia ab. Fugiat non iste asperiores reprehenderit et recusandae. Vel commodi rerum et eum occaecati quas.</description>
  <delivery>true</delivery>
  <price>166</price>
  <currencyId>RUR</currencyId>
  <vendor>Tromp, Ratke and Wyman</vendor>
  <picture>https://via.placeholder.com/640x480.png/004466?text=nam</picture>
</offer>
<offer id="6" available="true" type="vendor.model">
  <url>https://example.com/products/iure-qui-alias-ipsum</url>
  <barcode>GD-TEMPORIBUS</barcode>
  <name>Magni Quibusdam Architecto</name>
  <description>Ut maiores omnis incidunt commodi illum similique. Sit unde animi aut aut rerum sapiente modi. Minus sunt maxime ad ullam id recusandae corrupti.</description>
  <delivery>true</delivery>
  <price>362</price>
  <currencyId>RUR</currencyId>
  <vendor>Weissnat Group</vendor>
  <picture>https://via.placeholder.com/640x480.png/00cc11?text=sint</picture>
</offer>
<offer id="7" available="true" type="vendor.model">
  <url>https://example.com/products/rerum-pariatur-quae-dolorem-numquam-est</url>
  <barcode>GD-PARIATUR</barcode>
  <name>Fugit Qui Vitae</name>
  <description>A quo dolores numquam commodi nam. Quae quas nesciunt incidunt provident voluptas libero ut. Tempore occaecati mollitia at rerum consectetur velit. Qui qui quibusdam molestiae.</description>
  <delivery>true</delivery>
  <price>355</price>
  <currencyId>RUR</currencyId>
  <vendor>Kilback Inc</vendor>
  <picture>https://via.placeholder.com/640x480.png/00bb77?text=doloribus</picture>
</offer>
<offer id="8" available="true" type="vendor.model">
  <url>https://example.com/products/qui-voluptate-et-est-ullam-magnam-et</url>
  <barcode>GD-DOLORE</barcode>
  <name>Tempora Praesentium Vitae</name>
  <description>Dolorem recusandae sunt tenetur sit. Facilis laborum amet voluptas ullam eos expedita nam neque. Facere repellendus dolores omnis alias ullam esse. Vel aliquam inventore tenetur rerum.</description>
  <delivery>true</delivery>
  <price>562</price>
  <currencyId>RUR</currencyId>
  <vendor>Bayer-Dach</vendor>
  <picture>https://via.placeholder.com/640x480.png/009955?text=expedita</picture>
</offer>
<offer id="9" available="true" type="vendor.model">
  <url>https://example.com/products/dolorem-architecto-voluptas-odio-nulla-et-possimus-temporibus</url>
  <barcode>GD-ISTE</barcode>
  <name>Alias Cupiditate Ea</name>
  <description>Optio qui eaque reiciendis sequi. Dolores ab autem numquam id ut qui sequi. Et numquam aut dolorem et illo ab vitae sit.</description>
  <delivery>true</delivery>
  <price>683</price>
  <currencyId>RUR</currencyId>
  <vendor>Gorczany LLC</vendor>
  <picture>https://via.placeholder.com/640x480.png/00ddaa?text=necessitatibus</picture>
</offer>
<offer id="10" available="true" type="vendor.model">
  <url>https://example.com/products/consectetur-nam-asperiores-nisi-sit-odit</url>
  <barcode>GD-EX</barcode>
  <name>Quis Excepturi Sit</name>
  <description>Quos quisquam odio suscipit ipsa impedit sit ut. Beatae dolor voluptatem quia perspiciatis libero vel facere. Minima vel totam laborum eos tenetur.</description>
  <delivery>true</delivery>
  <price>978</price>
  <currencyId>RUR</currencyId>
  <vendor>Gorczany, Turner and Hansen</vendor>
  <picture>https://via.placeholder.com/640x480.png/00dd55?text=sit</picture>
</offer>
</offers>

</shop>
</yml_catalog>
```