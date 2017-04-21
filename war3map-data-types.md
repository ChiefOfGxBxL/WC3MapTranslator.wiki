# Map Files
_Unless otherwise specified, numerals are represented in little-endian_

|type|format|
|-------|-------|
|Integer| 	Integers are 4 bytes in Little Endian Order
|Short| 	Shorts, or "small integers", are from -16384 to 16383. They take 2 bytes and are in Little Endian Order.
|Float (real)| 	Reals are Floats. They take 4 bytes and are in Little Endian Order.
|Array| 	An array takes 1 byte (pointer?)
|UnitId| 	Integers takes 32 bytes. (46656 possibilities, they are like normal Integers)
|Flag| 	Boolean, or "Flags", take 4 bytes. In those 4 bytes, there are 32 bit, which can contains 32 flags.
|Water| 	Water Level (In the terrain) takes 4 bytes every cell, it handles 2 bytes for a total of 16 flags, and |the 2 lasts for the closest number to the Water Level.
|Custom Handle| 	An integer or a flag may share themselves some bytes. A byte may handle two or more differant data.
|Structured Handle| 	Unknown. They have various size.
|String| 	Strings are just like arrays of chars finished with a null char (From C++ : "\0"). Strings take string-length + 1 (because of the terminating character). Trigger strings take 12 bytes.
|Character| 	Each character takes a single byte. A character array composes a string.