
## known issues
### `undo` not work
> check: https://github.com/FooSoft/anki-connect/pull/384

- open addon folder

![image](https://github.com/feilongfl/ankiview-vscode/assets/10269596/14452f9f-8f44-48e3-8c8e-f08403b6435f)

- add `undo` function to `2055492159/__init__.py`

``` python
    @util.api()
    def guiUndo(self):
        self.window().undo()
        return True
```

![image](https://github.com/feilongfl/ankiview-vscode/assets/10269596/ee6bed10-edbd-4afd-9aca-6d97c3a962eb)

### Anki Connect Failed

![image](https://github.com/feilongfl/ankiview-vscode/assets/10269596/a8bc6df2-c68a-47a5-807c-f3671915e5b8)

- check if [Anki](https://apps.ankiweb.net/) and [AnkiConnect](https://ankiweb.net/shared/info/2055492159) is correct
- Check if http://localhost:8765 show `AnkiConnect v.6`
- check `Ankiview.api` is set correct

![image](https://github.com/feilongfl/ankiview-vscode/assets/10269596/ab1748dc-a6de-44b6-84a1-928fbd5d01bf)



