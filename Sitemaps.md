## Create a feed files

```bash
php artisan make:feed Sitemaps/Post -wi
```

## Filling the feed
```php
<?php

declare(strict_types=1);

namespace App\Feeds\Sitemaps;

use App\Models\Post;
use DragonCode\LaravelFeed\Data\ElementData;
use DragonCode\LaravelFeed\Feeds\Feed;
use DragonCode\LaravelFeed\Feeds\Items\FeedItem;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class PostFeed extends Feed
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
        return Post::query()->where('created_at', '>', now()->subYear());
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
        return 'sitemaps/posts.xml';
    }

    public function item(Model $model): FeedItem
    {
        return new Items\Sitemaps\PostFeedItem($model);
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

/** @property-read App\Models\Post $model */
class PostFeedItem extends FeedItem
{
    public function name(): string
    {
        return 'url';
    }

    public function toArray(): array
    {
        return [
            'loc' => route('posts.show', $this->model->slug),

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
        App\Feeds\Sitemaps\PostFeed::class => (bool) env('FEED_SITEMAP_POSTS_ENABLED', true),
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
```