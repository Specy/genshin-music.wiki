The app uses two custom music sheet formats, they are meant to be easy to add features to and produce a small file. They are two different formats, one for recorded songs and the other for composed songs. They are not meant to be human readable.

<b>WATCHOUT</b>: The song is inside of an array because the format allows for multiple songs to be in the same file, previously this wasn't the case, so make sure that you check if the object is an array, if it is, then get the songs inside of it. 
## General types
> Those are types that are used by both formats
```ts
//For Genshin (sky instruments will be defaulted to the Lyre when imported in genshin)
type InstrumentName = "Lyre" | "Zither" | "Old-Zither" | "DunDun" 
//For Sky
type InstrumentName = | "Piano" | "Contrabass" | "Guitar" | "Harp" | "Horn" | "Trumpet" | "Pipa" | "WinterPiano" | "Xylophone" | "Flute" | "Panflute" | "Ocarina" | "HandPan" | "Kalimba" | "ToyUkulele" | "Drum" | "Bells"
type Pitch = "C" | "Db" | "D" | "Eb" | "E" | "F" | "Gb" | "G" | "Ab" | "A" | "Bb" | "B"
```
<b> WATCHOUT:</b> The index of the note is relative to the position of the note in the keyboard, goes from top left to bottom right, this works fine in sky but doesn't in genshin, for that, use this conversion array to go from index notes to actual genshin notes:
```js
[6, 5, 4, 3, 2, 1, 0, 13, 12, 11, 10, 9, 8, 7, 20, 19, 18, 17, 16, 15, 14]
```

## Composed song
> Note that the songs will then be converted into the "Imported Music sheet format" once it's loaded in the song
```ts
//NOTE a layer is a hexadecimal string to be read as a bitfield, where by testing the bit at N position, you know if the layer N is toggled or not.
//The old format used a string bitfield instead, for example "0011" for layer 3 and 4 toggled
//A note inside of a column
type SerializedNote = [index: number, layer: string]

//A column, basically a beat of the song
type SerializedColumn = [tempoChanger: number, notes: SerializedNote[]]
type InstrumentNoteIcon = 'line' | 'circle' | 'border'
interface SerializedInstrumentData{
    name: InstrumentName //the name of the instrument
    volume: number 
    pitch: Pitch | ""
    visible: boolean
    icon: InstrumentNoteIcon //one of the icons used to show the note on the canvas 
    alias: string
}
//The whole song
interface SerializedComposedSong {
    name: string
    version?: 1 | | 2 | 3
    type: 'composed'
    data: {
        isComposed: boolean        //If the song was composed but isn't in the composed format
        isComposedVersion: boolean //If the song is in the composed format
        appName: "Sky" | "Genshin" //Sky can't import Genshin songs. Genshin can import Sky songs
    }
    bpm: number                  //bpm of the song
    pitch: Pitch                 //The pitch of the song
    instruments: SerializedInstrumentData[]
    breakpoints: number[]        //Numbers which indicate highlighted columns
    columns: SerializedColumn[]  //They indicate one beat, they contain the tempo changer and the notes
}
```
An example of a column is:
```ts
[1,[[2,"7"],[1,"1"]]]
```
You can view an example composed song [here](https://github.com/Specy/genshin-music/blob/dev/docs/assets/Example_Composed-Wintergatan-TOWRPN.skysheet.json)

## Recorded song
```ts
//The layer here is the same as the one in the composed song, old format might have a number instead 
type RecordedNote = [index:number, time:number, layer: string]
interface RecordedSong{
    name: string 
    version: 1 | 2
    type: 'recorded'
    data: {
        isComposed: boolean        //If the song was composed but isn't in the composed format
        isComposedVersion: boolean //If the song is in the composed format
        appName: "Sky" | "Genshin" //Sky can't import Genshin songs. Genshin can import Sky songs
    }
    instruments: SerializedInstrumentData[] //The instruments of the song, usually there is only one if it's hand recorded
    bpm: number
    pitch: PitchesType
    version: number,
    notes: RecordedNote[]
}
```
You can view an example recorded song [here](https://github.com/Specy/genshin-music/blob/dev/docs/assets/Example_Recorded-Tetris.skysheet.json)