## Create a feed files

```bash
php artisan make:feed Sitemaps/Product -i
```

## Filling the feed
```php
<?php

declare(strict_types=1);

namespace App\Feeds\Sitemaps;

use App\Feeds\Items\Sitemaps\ProductFeedItem;
use App\Models\Product;
use DragonCode\LaravelFeed\Data\ElementData;
use DragonCode\LaravelFeed\Feeds\Feed;
use DragonCode\LaravelFeed\Feeds\Items\FeedItem;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class ProductFeed extends Feed
{
    protected string $name = 'urlset';

    protected array $attributes = [
        'xmlns'       => 'http://www.sitemaps.org/schemas/sitemap/0.9',
        'xmlns:xhtml' => 'http://www.w3.org/1999/xhtml',
        'xmlns:image' => 'http://www.google.com/schemas/sitemap-image/1.1',
        'xmlns:video' => 'http://www.google.com/schemas/sitemap-video/1.1',
        'xmlns:news'  => 'http://www.google.com/schemas/sitemap-news/0.9',
    ];

    public function builder(): Builder
    {
        return Product::query();
    }

    public function root(): ElementData
    {
        return new ElementData(
            $this->name,
            $this->attributes
        );
    }

    public function filename(): string
    {
        return 'sitemaps/products.xml';
    }

    public function item(Model $model): FeedItem
    {
        return new ProductFeedItem($model);
    }
}
```

## Filling the feed item
```php
<?php

declare(strict_types=1);

namespace App\Feeds\Items\Sitemaps;

use DragonCode\LaravelFeed\Feeds\Items\FeedItem;

use function route;

/** @property-read \App\Models\Product $model */
class ProductFeedItem extends FeedItem
{
    public function name(): string
    {
        return 'url';
    }

    public function toArray(): array
    {
        return [
            'loc' => route('products.show', $this->model->slug),

            'lastmod' => $this->model->updated_at->toIso8601String(),

            'priority' => 0.9,
        ];
    }
}
```

## Adding a link to the general sitemap.xml file

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
    <sitemap>
        <loc>https://example.com/sitemaps/posts.xml</loc>
    </sitemap>
    <sitemap>
        <loc>https://example.com/sitemaps/other-sitemaps.xml</loc>
    </sitemap>
</sitemapindex>
```

## Enabling

Add a link to the feed class in the `config/feeds.php` file:

```php
return [
    'channels' => [
        App\Feeds\Sitemaps\ProductFeed::class => (bool) env('FEED_SITEMAP_POSTS_ENABLED', true),
    ],
];
```

## Links

Don't forget to add a link to the sitemaps folder in the [config/filesystems.php](https://github.com/laravel/laravel/blob/12.x/config/filesystems.php#L76-L78) file:

```php

    'links' => [
        public_path('storage')  => storage_path('app/public'),
        public_path('sitemaps') => storage_path('app/public/sitemaps'),
    ],
```

After that, run the console command:

```bash
php artisan storage:link
php artisan feed:generate
```

## Result

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml" xmlns:image="http://www.google.com/schemas/sitemap-image/1.1" xmlns:video="http://www.google.com/schemas/sitemap-video/1.1" xmlns:news="http://www.google.com/schemas/sitemap-news/0.9">
<url>
  <loc>https://example.com/products/deleniti-tempora-iure-et</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/beatae-itaque-sit-odit-enim-id-voluptatum-reiciendis-eos</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/rem-pariatur-tenetur-perferendis-nesciunt</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/minus-porro-aut-quidem-quos-excepturi-totam</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/amet-possimus-temporibus-non-consequatur-doloremque-dolorem-voluptas</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/officiis-iure-hic-minima-dolor-libero-provident</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/ut-cupiditate-velit-perferendis-et-dignissimos-voluptatem</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/unde-velit-voluptatem-aliquam-molestias-nobis</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/autem-libero-facere-non-id-reprehenderit-consectetur-eos</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
<url>
  <loc>https://example.com/products/omnis-quos-quam-qui</loc>
  <lastmod>2025-08-30T19:57:10+00:00</lastmod>
  <priority>0.9</priority>
</url>
</urlset>
```