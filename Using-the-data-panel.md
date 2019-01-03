The data panel is an additional ui component which you can use to store data to display.

By using the javascript api ``api.setData(key, value)``, you can send some data to the ui to be displayed.
The panel can be accessed through the top menu **UI->data**.

Some usage cases:

```javascript
// code to trace network requests
// -> we have our packet in register r1 and the length in r2
api.setData('packet_out_' + time_millis, Memory.readByteArray(this.context.r1, parseInt(this.context.r2)));

// we want to just send an huge list of json random stuffs and later we want to see it without get mad
var i = 0;
while(i < 100000000000) {
    api.setData('stuff_n_' + i, {
        'key': val,
        'more': { 'test', val2 }
    });
    i++;
    Thread.sleep(1);
}
```

The data will be displayed in the ui, and since the data type is an ArrayBuffer (raw bytes) it will be displayed as an hexdump.
Dwarf actually handle (shows differently) 3 kinds of data types: 
- bytes: displayed as hexdump
- strings: displayed as text
- objects: displayed as pretty printed json