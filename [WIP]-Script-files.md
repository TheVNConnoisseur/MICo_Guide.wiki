# Version 2

## File structure

### Header

#### Unknown 1

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: unknown.

#### Unknown 2 count

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: unknown.

#### Unknown 3 count

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: unknown.

#### `Jump` label count

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: indicates how many Jump labels are in the file.

#### SDT key offset

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: indicates the offset where the key for validating the SDT file resides. It is fundamentally the same as this [one key](/TheVNConnoisseur/MICo_Guide/wiki/Initialization-file#sdt-encrypted-key).

#### `Jump` label index

- **Length:** [`Jump` label count](#jump-label-count) * (`Jump` label name + `Jump` label offset) bytes
- **Type of value:** -
- **Purpose**: is where the metadata of all labels for the SDT file resides.

##### `Jump` label name

- **Length:** -
- **Type of value:** string
- **Purpose**: indicates the name of the current label. It is terminated with a `0x00` byte.

##### `Jump` label offset

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: indicates the relative offset of the current label. 
## (STILL NOT KNOWN RELATIVE TO WHAT)

