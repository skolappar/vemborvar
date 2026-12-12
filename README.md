# Vem bor var?

Vem bor var? is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://vemborvar.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/vemborvar

> Tre djur väntar i gläntan och tre bon står på ängen. Barnet drar varje djur till sitt bo och hör vad boet heter när det blir rätt.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Tre djur väntar på marken i gläntan och tre bon står på ängen. Barnet drar varje djur till
sitt bo: **fågeln till boet, räven till grytet, ugglan till hålan, myrorna till stacken,
biet till kupan, grodan till dammen**. Rätt bo ger ett kvitter, konfetti och en stjärna;
fel bo ger ett vänligt nej och djuret hoppar tillbaka — inget tas bort och inget straffas.

Spelet tränar **omvärldskunskap**: vilket hem varje djur har, och ord för bon som barn
möter i naturen (*bo, gryt, håla, stack, kupa, damm*). Kunskapen om *hem* är nästa steg
efter Mata djuren, där samma djur kopplades till sin *mat*.

## Två rundor och en fest

| runda | djur och bon |
| --- | --- |
| 1 | fågel–bo, räv–gryt, uggla–håla |
| 2 | myra–stack, bi–kupa, groda–damm |

Bon och djur blandas om varje runda. Medaljerna högst upp visar vilka djur som hittat hem.
Efter båda rundorna kommer festen, där alla sex paren ligger som kort och kan tryckas på för
att höra meningen igen.

## Filer

- `index.html` — skal, iPad-metataggar, manifest
- `app.js` — allt spel: canvas, ljud (WebAudio), röst, drag och släpp, testkrok `window.__vb`
- `kotten.js` — figuren (KOTTEN.drawAtFeet)
- `ljud/` — 22 färdiga röstfiler från Shipholm + `lines.js` (mening → fil)
- `sw.js` — cache-first, `kotten-vemborvar-v1`
- `icon-180.png`, `icon-512.png`, `delningsbild.png`, `manifest.webmanifest`
- `larare.html` — lärarsida (Lgr22, vad som tränas)

## Testkrok

```js
__vb.start()                  // börja spela
__vb.state()                  // runda, bon, djur, kvar, fel, storlek
__vb.djurPos('rav')           // djurets position
__vb.hemPos('gryt')           // bons position
__vb.dragDjur('rav','gryt')   // dra djuret till ett bo (rätt eller fel)
__vb.skip()                   // hoppa vidare till nästa runda
```

Fälten i `state()` är `bo`, `djur`, `klar` per post, så en genomspelning kan kontrolleras
utan att gissa på koordinater.

Testat i 768×1024 och 1024×768 med riktiga PointerEvents, noll JS-fel i `window.__errs`.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
