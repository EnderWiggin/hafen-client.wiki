ALT+F opens filter window, type queries there and matching items in any inventory will be highlighted.

###Simple search
Just enter text and items with matching names will get highlighted

###Full text search 
`txt:[text]` - will search for `[text]` in any text field in item tooltip (currently only Name and Coinage)

###Contents search
Full format `has:[txt][sign][value]` will highlight all items that have _[txt]_ in their contents in quantity specified by `[sign]` and `[value]`.  
Examples:
- `has:water` will search for items that have water in their Contents.
- `has:water>2` will search for items that contain more than 2L of water.
- `has:water+3` will search for items that contain atleast 3L of water.
- `has:water<10` will search for items that contain less than 10L of water.
- `has:water=2` will search for items that contain exactly 2L of water.

### Quality search 
Full format: `q:[type][sign][value][opt]`
- `[type]` is type of quality (min, max, average, essence, vitality, substance). You can write type not fully (ess will match essence, for example). If you omit type, it will be detected by `[opt]` (**>** means _max_, **<** means _min_, **=** and **~** means average). If `[opt]` not present too - then type selected to display on item (`Options->Display->Show single quality as`) will be used.
- `[sign]` is either **>**, **+**, **<**, **=** and works the same as for [Contents search](#contents search).

Some examples:
- `q:>5` will highlight all items with default quality (`Options->Display->Show single quality as`) higher than 5
- `q:min<12` or `q:<12<` will highlight items with minimum quality less than 12
- `q:ess+21` will highlight all items with essence of at least 21

### Curiosity search
Supports **lp**, **xp**, **mw** tags. They are interchangeable in examples below:
- `lp:` will highlight any item that gives lp.
- `lp:>X` will highlight any item that gives more than `X` lp.
- other signs (**+**, **<**, **=**) work the same as in [Contents search](#contents search).

### FEP search
Full format: `fep:[type][sign][value]`. `[sign]` and `[value]` work same as in [Contents search](#contents search). `[type]` is name of attrribute to search (like strength, itellect, perception).  
Examples:
- `fep:str>2` will highlight any food that gives more than 2 strength FEP