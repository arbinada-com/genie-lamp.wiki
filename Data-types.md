# Basic data types

The basic data types are internal model core scalar types, they can be used anywhere, i.e. to define types of attributes.

Base type | Description | Platform-specific representation examples
----------|-------------|----------------------------
**Numeric types** |
bigint | Signed integer value from –9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | longlong, Int64, bigint
currency | Monetary data type | currency, money, decimal(18, 4)
decimal | Fixed length number | decimal, decimal(N), numeric(N, M)
float | floating point value | float, real
int | Signed integer value from –2 147 483 648 to 2 147 483 647 | int, integer, Int32
integer | Another alias for "int" |
shortint | Signed integer value from –32,768 to 32,767 | short, Int16, smallint
smallint | Another alias for "shortint" |
tinyint | Another alias for "byte" |
**Date and time types** |
date(*) | Date value without time | Date, date, datetime
datetime(*) | Date and time value | DateTime, datetime, timestamp
time(*) | Time value | Time, datetime, time
**Character types** |
ansichar | ANSI character | byte, char(1)
ansistring | ANSI (single byte) string(**) | string (with encoding/decoding), varchar(255)
char | Unicode character | char, nchar(1)
ntext | Unicode text (unlimited length string) | string, ntext, nvarchar(max)
string | Unicode string(**) | string, nvarchar(255)
text | ANSI text | string (with encoding/decoding), text, varchar(max)
**Logical types** |
boolean | Binary logic value "true"/"false" | bool, bit
**Other types** |
binary | Array of bytes(**) | byte\[255\], varbinary(255)
blob | Unlimited bytes array | byte[], varbinary(max)
byte | Single byte value | byte, tinyint, binary(1)
uuid | Universally Unique IDentifier | Guid, uniqueidentifier

* (*) Range of values depends on target platform
* (**) When persisted, the length is limited up to 255 characters by default. You should specify the length explicitly to override. You may also specify `fixed="true"` attribute to declare fixed length string when declaring attribute or user data type.

# User defined types

You can define your own data type and use it like base type.

    <Type name="TObjectId" baseType="int" />
    <Type name="TProductReference" baseType="string" length="7" fixed="true" required="true" />
    <Type name="TCaption" baseType="string" length="100" required="false" />
    <Type name="TPhone" baseType="string" length="20" required="false" />
    <Type name="TEmail" baseType="string" length="80" required="false" />
