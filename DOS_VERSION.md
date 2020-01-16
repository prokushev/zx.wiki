# DOS VERSION
0103h (259)

Get the DOS issue and version numbers.

## ENTRY CONDITIONS
	None

## EXIT CONDITIONS
		D=Issue
		E=Version (within issue)
	Always:
		AF BC HL IX corrupt
		All other registers preserved

| A | F | B | C | D | E | H | L | A' | F' | B' | C' | D' | E' | H' | L' | IXH | IXL | IYH | IYL | |
| - | - | - | - | - | - | - | - | -- | -- | -- | -- | -- | -- | -- | -- | --- | --- | --- | --- | --- |
|   |   |   |   |   |   |   |   |    |    |    |    |    |    |    |    |     |     |     |     | Changes |
|   |   |   |   |   |   |   |   |    |    |    |    |    |    |    |    |     |     |     |     | Same    |
