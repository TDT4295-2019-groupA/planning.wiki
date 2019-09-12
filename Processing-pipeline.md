Peders forslag til ny pipeline:

![](https://raw.githubusercontent.com/TDT4295-2019-groupA/planning/master/dist/processing_pipeline.svg)

# forklaring

Etter en del eksperimentering har jeg kommet frem til at Chisel koden for å tolke en struct
som representere current tilstanden på hele pianoet vil bli enorm og knotete.
Det er også vanskelig se om en note har blit skrudd av og på igjen mellom hvis det skjedde mellom to state pushes fra mikrokontrolleren.
Dette vil merkes når vi legger til støtte for envelopes.
Jeg har derfor kommet frem til en bedre løsning:
- Mikroprosessor håndterer midi input og knappe events.
- For hver event bestemmer den hvilken generator på fpgaen som skal håntere denne noten
- derretter komuniseres dette til fpga som en event over SPI
Dette gjør mikroprosessoren viktigere i designet igjen, ettersom den får oppgaven om å fordele arbeid over et array med lydgeneratorer (tenk polytonekanaler).
Dette gjør også chisel koden MYE enklere og i tilleg agnostisk til mye av midi standarden
    - Den trenger ikke vite om kanaler, den trenger bare å vite hva den skal generere
      
      (med mindre vi introduserer pitchbending, da må vi per generator assigne en midi-kanal så den vet hvilken av de 16 pitchwheelsene den skal bruke)
      (dette er fort gjort å legge til)
    
Samtalen med FPGA må nå støtte to typer pakker:

    - en for å sette staten til en lydgenerator (note-on og note-off kan være den samme pakketypen, der note-off har alle verdier satt til 0)
    - en for å sette global synth state, som envelope verdier og master volumet (evt. også pitchwheels verdier per midi kanal)