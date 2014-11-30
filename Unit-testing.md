Unit tests are automatically performed using [busted](http://olivinelabs.com/busted/). It depends on `luarocks`.

Busted v2 doesn't support the `-l` flag, so for now unit testing depends on v1.10. To grab it, run this in a directory of your choice:
```
git clone https://github.com/Olivine-Labs/busted/
```
Then install version 1.10:
```
cd busted && git checkout v1.10.0 && sudo luarocks make && cd ..
```
If all went well, you'll now be able to run `make test` (for koreader-base) and `make testfront` (for the frontend).