# Pokémon Sun and Moon

| Address    | type     | Contend                        |
| ---------- | -------- | ------------------------------ |
| 330D 8FC0  | s32      | money                          |
| 330D 7898  | u8       | repel                          |
| 330D 5934  | item     | first item in item-bag         |
| 330D 6480  | item     | first item in medicine-bag     |
| 330D 62CC  | item     | first item in TM-bag           |
| 330D 5FEC  | item     | first item in KeyItem-bag      |
| 330D 657C  | item     | first item in Berry-bag        |
| 330D 669C  | item     | first item in ZCrystal-bag     |


## Special Types
### Item (32-bit)
```C
typedef struct {
	u32 id:10;
	u32 count:10;
	u32 isMultiuse:1;
	u32 unknown:11;
}
```
max Item ID: 920

