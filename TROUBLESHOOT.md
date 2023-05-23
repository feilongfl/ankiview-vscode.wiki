
## `undo` not work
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

## Anki Connect Failed

![image](https://github.com/feilongfl/ankiview-vscode/assets/10269596/a8bc6df2-c68a-47a5-807c-f3671915e5b8)

- check if [Anki](https://apps.ankiweb.net/) and [AnkiConnect](https://ankiweb.net/shared/info/2055492159) is correct
- Check if http://localhost:8765 show `AnkiConnect v.6`
- check `Ankiview.api` is set correct

![image](https://github.com/feilongfl/ankiview-vscode/assets/10269596/ab1748dc-a6de-44b6-84a1-928fbd5d01bf)

## Customize style for ankiview

> TL;DR
>
> Use `ankiview` class

Ankiview will add `ankiview` class to anki cards.

For Example:
Show different picture on different devices.

### Card Tamplate

```html
{{FrontSide}}

<hr id=answer>

<tts service="android" voice="ja_JP">
{{正面}}
</tts>

{{背面}}

<div class=imagev>{{image-Vertical}}</div>
<div class=imageh>{{image-Horizontal}}</div>
```

### CSS

``` css
.card {
 font-family: arial;
 font-size: 24px;
 text-align: center;
}

tts {
	display: none;
}

.imageh{
  width:50%;
  display: block;
  margin-left: auto;
  margin-right: auto;
}

.imagev{
  width:80%;
  display: block;
  margin-left: auto;
  margin-right: auto;
}

.win .imagev {
	display: none;
}
.mac .imagev {
	display: none;
}
.linux .imagev {
	display: none;
}
.ankiview .imagev {
	display: none;
}
.mobile .imagev {
}

.win .imageh {
}
.mac .imageh {
}
.linux .imageh {
}
.mobile .imageh {
	display: none;
}
.ankiview .imageh {
}
```



