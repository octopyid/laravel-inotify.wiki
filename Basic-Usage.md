# Usage

## Basic Usage

```php
use Octopy\Inotify\Inotify;
use Octopy\Inotify\Contract\Event;
use Octopy\Inotify\Contract\Watcher;

$inotify = new Inotify('foo.txt', function (Event $event) {

    $event->on(IN_MODIFY, function (Watcher $watcher) {
        // do something
    });
    
    $event->on(IN_DELETE, function (Watcher $watcher) {
        // do something
    });
});

$inotify->watch();
```

See : https://www.php.net/manual/en/inotify.constants.php for more events.

### Dependency Injection

Sometimes you want to use dependency injection class instead of the classic way.

```php
use Illuminate\Console\Command;use Octopy\Inotify\Inotify;
use Octopy\Inotify\Contract\Event;
use Octopy\Inotify\Contract\Watcher;

class InotifyCommand extends Command
{
    /**
     * @param Inotify $inotify
     */
    public function __construct(protected Inotify $inotify)
    {
        parent::__construct();
    }

    /**
     * Execute the console command.
     *
     * @return int
     */
    public function handle()
    {
        $this->inotify->source('foobar.txt');
        
        $this->inotify->event(function (Event $event) {
        
            $event->on(IN_MODIFY, function (Watcher $watcher) {
                // do something
            });
            
            $event->on(IN_DELETE, function (Watcher $watcher) {
                // do something
            });
        });

        $this->inotify->watch();
    }
}
```

See : https://www.php.net/manual/en/inotify.constants.php for more events.
