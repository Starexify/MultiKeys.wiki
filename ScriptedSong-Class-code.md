For adding key counts to a `ScriptedSong`, create a `setupMultikey()` function, for example:
```haxe
class TutorialSong extends ScriptedSong {
    function new() {
        super("tutorial");
    }

    function setupMultikey() {
        // Add other logic if needed...
        Strumline.KEY_COUNT = 8;
    }
}
```