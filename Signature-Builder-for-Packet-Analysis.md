In order to automate the checking for packet code coverage, to maintain packet format integrity, and to assist the analysis process by using Packet Parser.

# Packet Documenting Format
For Parser Revision: v5

## Table of content
1. [Keywords](#keywords)
2. [Background Infomation](#Background-Infomation)
    1. [Signature for different data size](#Signature-for-different-data-size)
3. [Packet Documentation](#Packet-Documentation)
    1. [Syntax & Available Options](#Syntax--Available-Options)
4. [Example](#Example)
    1. [Example for Options](#Example-for-Options)
        1. [Example For Reference](#Example-For-Reference)
        2. [Example For Function & Parameter](#Example-For-Function--Parameter)
        3. [Example For Type](#Example-For-Type)
        4. [Example For SubCate](#Example-For-SubCate)
        5. [Example For Fragment](#Example-For-Fragment)
        6. [Example For EOP](#Example-For-EOP)
        7. [Example For Repeatable](#Example-For-Repeatable)
    2. [Real Code](#real-code)
        1. [Case1](#case-1)
        2. [Case2](#case-2)
        3. [Case3](#case-3)

## Keywords
**Packet Parser**: a webpage that allows you to do packet analysis on, and it provides packet parsing for all known packets. Also, it has a fancy UI to assist in your analysis. :smile:

**Signature Builder**: a c#.net core program that parses all the documented packets into JSON file for Packet Parser.

## Background Infomation
All the packet data that represent numbers are in little-endian format. You have to convert to big-endian format if you decrypt and analyze packets manually without Packet Parser.

### Signature for different data size
| Signature | Data Size | Meaning |
| --: | :-- | :-- |
| $1 | [BYTE] 1 Byte | This place takes 1 byte only |
| $2 | [WORD] 2 Bytes | This place takes 2 bytes only |
| $4 | [DWORD] 4 Bytes | This place takes 4 bytes only |
|$gbk | **VARIABLE LENGTH** | This place until the end of packet is GBK string. |
| 64$4 | [DWORD] 4 Bytes | This place is for FormatString param, and the param is numeric value |
| 73$4$gbk | **N/A** | This place is for FormatString param, and the param is a string |
| 00 | **N/A** | This place is for padding (can be repeated) |
| **_A-F0-9_** | **VARIABLE LENGTH** | The packet must exactly match this signature place |

## Packet Documentation
If you are looking for a usage example, please go to the [Example](#Example) section.

### Syntax & Available Options
The documentation should be started with `<parser>` tag and ended with `</parser>` tag, everything enclosed will be considered as a format within the same packet.  
In order to be compatible with the c# source code, `/// ` must be placed before the actual content.  
All Description and Options are separated with ":" (colon).  
For all unknown data, use `Data#` as its name. (# is the positional number, the 1st data is 1)
***

1. `R` (Data Reference)  
    This option is for lookup the data from the client database then show the content of the lookup result.  
    Available Databases, _[ ]_ enclosed is/are default column if not specify:  
    + MAP: block, [name]
    + NPC: attributes, [name], [name2], phyle
    + ITEM: buffdec, dec, [name]
    + SKILL: buffdec, dec, dec2, [name]
    + FS (Format String): [title], content

    `You must provide the database name.`  
    (See [Example For Reference](#Example-For-Reference), [Real Case - Case 1](#Case-1))

2. `Fn` (Parser's Function)  
    Data with this option will be passed to the nominated function as the first parameter.  

    `You must provide the function name.`  
    (See [Example For Function & Parameter](#Example-For-Function--Parameter), [Real Case - Case 3](#Case-3))

3. `P` (Function Parameter)
    Mark this data as a parameter for the Parser's Function (Fn) option.  

    `You must provide the parameter name same as those provided in 'Fn'.`  
    `!! You must add '@' before the actual parameter name !!`  
    (See [Example For Function & Parameter](#Example-For-Function--Parameter), [Real Case - Case 3](#Case-3))

4. `T` (Data Type)
    Force the parser to parse this data as the provided type.  
    Possible values are: byte, short, ushort, int, uint, long, ulong  

    `You must provide the data type.`  
    (See [Example For Type](#Example-For-Type))

5. `+ SubCate`  
    Used when the packet seems to have a sub-category (subcate).  
    Then you have to create subcate signature for each subcate.  
    One packet can only contain One `+ SubCate`.  

    `You must provide the subcate name / description.`  
    (See [Example For SubCate](#Example-For-SubCate), [Real Case - Case 1](#Case-1), [Real Case - Case 2](#Case-2))

6. `+ Fragment`  
    Used when the packet contains datum that can be found on the c# class from the server source code. (ie: HeroModel, ItemDescription)  

    `You must provide the packet fragment's source file location.`  
    (See [Example For Fragment](#Example-For-Fragment), [Real Case - Case 3](#Case-3))

7. `EOP` (End Of Packet)
    Used when the packet contains only the header/a byte without a packet body.  

    `You only need to type this. "pack" keyword will be optional once 'EOP' is provided.`  
    (See [Example For EOP](#Example-For-EOP), [Real Case - Case 2](#Case-2))

8. `+ REP` / `- REP` (Repeatable Starts / Repeatable Ends)
    Used when the enclosed signature can be repeatly parsed until it no longer match the enclosed signature.  

    `You need to ensure both open and close tag are come in pair.`  
    (See [Example For Repeatable](#Example-For-Repeatable), [Real Case - Case 3](#Case-3))

9. `+ Jump`  
    Used when some subcates have only a small difference, and/or the signature are duplicated.  

    `You must provide the jump mark, the jump mark should be unique within the same function.`  
    (See [Real Case - Case 2](#Case-2))

## Example
### Example for Options

#### Example For Reference
**_Select wanted columns_**  
@See: [Real Case - Case 1](#Case-1)
```
R[<database>,<columnName-1>,<columnName-N>,...]
R[FS,title,content]
R[NPC,name]
```

**_Select default column_**  
@See: [Real Case - Case 1](#Case-1)
```
R[<database>]
R[NPC]
```

***

#### Example For Function & Parameter

**_Call function with static parameters_**
```
Fn[<functionName>,<param-1>,<param-N>,...]
Fn[eTestFunc,test,123]
```

**_Call function with dynamic parameters_**  
@See: [Real Case - Case 3](#Case-3)
```
Fn[<functionName>,@<paramName-1>,@<paramName-1>,...]
Fn[eTestFunc,@EntityID,@EntityName]
```

**_Call function without parameter_**  
@See: [Real Case - Case 1](#Case-1)
```
Fn[<functionName>]
Fn[eTestFunc]
```

**_Auto parse format string_**  
@See: [Real Case - Case 1](#Case-1)
```
Fn[parseFS]
```

***

#### Example For Type
```
T[<dataType>]
T[byte]
T[short]
T[ushort]
T[int]
T[uint]
T[long]
T[ulong]
```

***

#### Example For SubCate

```
+ SubCate              // <-- put this in packet body
```

**_SubCate with static body_**  
@See: [Real Case - Case 2](#Case-2)
```
SubCate[<subcateNameHere>]:<subCateHeaderHere>   // <-- this means the subcate must begins with the hex provided

SubCate[Begins]:00                               // 

SubCate[Formated]:DEADBEEF
```

**_SubCate with dynamic body_**  
@See: [Real Case - Case 1](#Case-1)
```
SubCate[<subcateNameHere>]
<SubCate Body>
```

***

#### Example For Fragment
@See: [Real Case - Case 3](#Case-3)
```
+ Fragment[<fragmentMark>@<relativePathToSourceFile>]  // <-- put this in packet body
+ Fragment[HeroEffects@Feather_Server/Entity/PlayerRelated/Model/Effect.cs]

Fragment[<fragmentMark>]                               // <-- replace the header Packet[...]
Fragment[HeroEffects]
```

***

#### Example For EOP
@See: [Real Case - Case 2](#Case-2)
```
EOP                    // <-- put this in packet body
```

***

#### Example For Repeatable
@See: [Real Case - Case 3](#Case-3)
```
+ REP                  // <-- put this in packet body
<Packet Body>
- REP                  // <-- put this in packet body
```

### Real Case
### Case-1
**Complete Example for _Spawn NPC Packet_ (With Comment)**  
Full Packet Hex (6th subcate): `__ 6980 21690000 b000 9a00 01 80 01 ee130000 00 00 0000 0000 00 66420f00 64 32bf0400 00`  
```csharp
/// <parser>
/// Packet[Spawn NPC]:6980                  // Packet Header
/// EntityID:$4                             // 1st data in packet (size: 4-byte)
/// LocX:$2                                 // size: 2-byte
/// LocY:$2                                 // size: 2-byte
/// Facing:$1:Fn[eFacing]                   // size: 1-byte
/// NPC Cate:$1:Fn[eNPCCate]                // size: 1-byte
/// Animate Time (sec):$1                   // size: 1-byte
/// ModelID:$4                              // size: 4-byte
/// Health Bar:$1                           // size: 1-byte
/// Data6:$1                                // size: 1-byte
/// Data7:$2                                // size: 2-byte
/// Data8:$2                                // size: 2-byte
/// + SubCate                               // subcate begins
/// pack                                    // end of subcate and packet
///                                         // all empty lines can be omitted, but kept for readability
/// SubCate[Direct GBK Named]               // 1st subcate
/// Name:$gbk                               // variable length gbk string
/// 
/// SubCate[Named with ID - 1 Name]         // 2nd subcate
/// pad-1                                   // 1 padding byte (00)
/// Name:$4:R[NPC]                          // variable length gbk string
/// 
/// SubCate[Named with ID - 2 Names]        // 3rd subcate
/// pad-1                                   // 1 padding byte (00)
/// FormatStringID:$4:Fn[parseFS]           // format string with function "parseFS"
/// NameID:64$4:R[NPC,name,name2]           // query the NPCdb and display 2 columns: name and name2
/// 
/// SubCate[Named with ID, GBK]             // 4th subcate
/// pad-1                                   // 1 padding byte (00)
/// FormatStringID:$4:Fn[parseFS]           // format string with function "parseFS"
/// NameID:64$4:R[NPC]                      // query the NPCdb and display the default column
/// Owner Name:73$4$gbk                     // param for format string in GBK
/// 
/// SubCate[Named with ID, LV]              // 5th subcate
/// pad-1                                   // 1 padding byte (00)
/// FormatStringID:91b00a00:Fn[parseFS]     // packet must match this value if it is this subcate, and parse with "parseFS"
/// FormatStringID:$4:Fn[parseFS]           // format string with function "parseFS"
/// NameID:64$4:R[NPC]                      // query the NPCdb and display the default column
/// Level:64$4                              // param for format string in number
/// 
/// SubCate[Named with ID, FSID]            // 6th subcate
/// pad-1                                   // 1 padding byte (00)
/// FormatStringID:6c420f00:Fn[parseFS]     // packet must match this value if it is this subcate, and parse with "parseFS"
/// NameID:64$4:R[NPC]                      // query the NPCdb and display the default column
/// Sub-Name:64$4:R[FS]                     // query the FormatStringDB and display the default column
/// 
/// SubCate[Named with GBK, GBK]            // 7th subcate
/// pad-1                                   // 1 padding byte (00)
/// FormatStringID:$4:Fn[parseFS]           // format string with function "parseFS"
/// Pet Name:73$4$gbk                       // param for format string in GBK
/// Owner Name:73$4$gbk                     // param for format string in GBK
/// 
/// </parser>
```


### Case-2
**Complete Example for _TaskLog_**  
```csharp
/// <parser>
/// Packet[TaskLog]:A91A
/// + SubCate
/// pack
/// 
/// SubCate[Begins]:00
/// EOP                     // this subcate only contains "00" and no other data.
/// 
/// SubCate[Display]:09
/// EOP                     // this subcate only contains "09" and no other data.
/// 
/// SubCate[Normal Task Avaliable]:01
/// + Jump[A]               // after jump complete, then back to "+ SubCate"'s next line ("pack")
/// 
/// SubCate[Normal Task Avaliable]:02
/// + Jump[A]               // after jump complete, then back to "+ SubCate"'s next line ("pack")
/// 
/// SubCate[Normal Task Avaliable]:04
/// + Jump[A]               // after jump complete, then back to "+ SubCate"'s next line ("pack")
/// 
/// Jump[A]
/// Data1:$2
/// Data2:$2
/// Lv. Req.:$1
/// Task Attempted:$1
/// Max Attempt Allowed:$1
/// pad-1
/// FormatStringID:$4:Fn[parseFS]
/// Task Cate:64$4:R[FS]
/// Task Name:64$4:R[FS]
/// Task Duration:64$4:R[FS]
/// Task NPC:64$4:R[FS]
/// Task Map:64$4:R[FS]
/// NPC X:64$4:R[FS]
/// NPC Y:64$4:R[FS]
/// 
/// </parser>
```


### Case-3
**Complete Example for _Hero Effects_**  
#### Part 1 (Main Function)
```csharp
/// <parser>
/// Packet[Hero Effects]:6F
/// HeroID:$4
/// + Fragment[HeroEffects@Feather_Server/Entity/PlayerRelated/Model/Effect.cs]
/// pack
/// 
/// 
/// </parser>
```

#### Part 2 (Fragment Function)

```csharp
/// <parser>
/// Fragment[HeroEffect]
/// + REP
/// EffectID:$4:Fn[eHeroEffect,@AniDur,@Layer,@OL]
/// Layer:$1:P[@AniDur]
/// Infinitely:$1:P[@OL]
/// - REP
/// 
/// </parser>
public void toFragment(ref PacketStream stream)
{
    stream
        .writeDWord(0x000CD100 + effectID)
        .writeByte(animationDuration)
        .writeByte(layer)
        .writeByte(onceOrLoop);
}
```