# Luften – vad luften består av, kemi åk 4–6

Luften – vad luften består av, kemi åk 4–6 is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://luften.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/luften

> Luftens sammansättning och egenskaper: kväve, syre, förbränning, rost och fotosyntes. Kemi åk 4–6.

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

Luftens sammansättning och egenskaper: kväve, syre, förbränning, rost och fotosyntes. Kemi åk 4–6.

![Luften – vad luften består av, kemi åk 4–6](public/kort.png)

**Spela:** https://luften.skolappar.org · **På Skolappar:** [skolappar.org/app/luften](https://www.skolappar.org/app/luften) · öppen källkod (MIT)

## Om appen

Luften tränar luftens egenskaper och sammansättning i kemi åk 4–6. Varje fråga visar en scen som ritas i koden: en cirkel som delar upp luften i sina gaser, ett brinnande ljus under ett glas med en rostig spik bredvid, och ett träd med lungor där koldioxid och syre byter plats. Frågan skrivs och läses upp med förinspelad röst, och eleven trycker på ett av tre stora svarskort.

Rätt svar ger en stjärna och en förklaring som skrivs och läses upp. Fel svar kostar ingen stjärna: första felet ger en ledtråd, och efter två försök pulserar rätt kort.

Nivå 1 handlar om vad luften består av: ungefär 78 delar kväve, 21 delar syre och 1 del argon och andra gaser, och varför kroppen behöver syre. Nivå 2 handlar om eld och luft: varför ett ljus slocknar under ett glas, vad som bildas vid förbränning, varför järn rostar och varför en blöt filt släcker en brasa. Nivå 3 handlar om luft i naturen: fotosyntesen, skogens betydelse och vad som händer med syret när bensin brinner.

15 frågor, 15 stjärnor, cirka fem minuter. Alla meningar finns både skrivna och som mp3, så appen fungerar med ljudet avstängt. Inga konton, ingen reklam, inga länkar ut, inga uppgifter om barn.

## Läroplanen

Luften följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Luftens egenskaper och sammansättning. (KE.4-6.1.4)

## Om Skolappar

Luften är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Luften körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
