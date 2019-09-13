
# Sound theory:

Lyd har to egenskaper: **frekvens** og **volum**.

![](https://www.investopedia.com/thmb/nB5UnqPtMiVG-3I_OHgzfp2WKnM=/980x0/filters:no_upscale():max_bytes(150000):strip_icc():format(webp)/dc-vs-ac-alternating-current-sine-wave-waveform-5b74a6e146e0fb005063fb8e.png)

Frekvensen (målt i Hertz (Hz) (S^(-1)))) bestemmer hvor lys eller mørk tonen er, og amplituden bestemmer volum. 

## PCM (Pulse-code modulation)

Arbitrære lydbølger må formidles på en eller annen måte. Dette gjør vi med PCM:

![](https://upload.wikimedia.org/wikipedia/commons/b/bf/Pcm.svg)

På Y aksen har vi målingen av posisjonen til høyttalerelementet, på y aksen har vi tid.

Lydbølgen blir laget i form av **samples**. (Tenk på det som en *frame* i video). Disse *samplene* måler vi 44100 ganger iløpet av sekundet. Etter Nyquist sin teori betyr dette av vi kan representere lyder opp til 22.05Khz, hvilket er greit siden mennesker hører maks opptil 20KHz.

CD kvalitet er 16 bit per sample - 2 bytes.

## Polytone

To bølger kan kombineres ved å addere hver sample sammen:

![](https://s3-us-west-2.amazonaws.com/courses-images/wp-content/uploads/sites/1989/2017/06/13225738/figure-17-10-04a.jpeg)

Tenk på det som å addere sinuskurver i GeoGebra.

Ved å addere flere sinuskurver sammen kan vi lage enhver bølge.

![](http://www.thepulsar.be/images/generating-sine-wave-from-square-waves/sine2.png)

Vi kan finne ut hvilke frekvenser et lydsignal består av med Fourier analyse (Matten som muliggjør fete  frequency visualizers på mp3 spilleren din)

## Timbre

Timbre er lydens "tekstur", en guitar og en trompet, selv om de begge spiller en A på 440Hz har forskjellig tekstur. Teksturen er definert av de harmoniske overtonene. Kort sakt: bølgeformen.

For simple lydgeneratorer har vi disse kjente bølgeformene:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/77/Waveforms.svg/1024px-Waveforms.svg.png)

## youtube

[For the interested](https://www.youtube.com/watch?v=cIQ9IXSUzuM)

## Low-pass / High-pass filter

todo

# Musikkteori

# 12-tone equal temprament

Hver oktav er en fordobling/halvering av frekvens, hver oktav er delt opp i 12 halvtoner. Tonen A er tunet til 440Hz. Derav har vi: 

f = 440 * 2 ^ (n/12)

der n=0 er noten A midt på pianoet

## Sound Envelopes

Se her: [teachmeaudio](https://www.teachmeaudio.com/recording/sound-reproduction/sound-envelopes/)

Disse kan brukes for å gi tonene en hvis karakter


