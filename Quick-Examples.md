* [Quick Brown Fox](#QuickBrownFox)
* [Arithmetic Expressions](#ArithmeticExpressions)

---


## <a name="QuickBrownFox"></a>Quick Brown Fox

The following creates a parser which parses sentences of the form "The something something animal jumps over the something animal.":

```javascript
parser = Iambic.compileParser(
  "Sentence := 'The ' DescribedThing ' jumps over the ' DescribedThing '.' " +
  "DescribedThing := Adjective* Noun " +
  "Adjective := Word !(' jumps' || '.') " +
  "Noun := Word &(' jumps' || '.') " +
  "Word := /\\s*/ /[^\\s.]+/"
);
```

### Example 1

Running this:

```javascript
result = parser.parse('The fox jumps over the dog.');
```

will produce an object in `result` of the following form:

```javascript
{ type : 'Sentence', children : [
  'The ',
  { type : 'DescribedThing', children : [
    { type : 'Noun', children : [ { type : 'Word', children : [ '', 'fox' ] } ] }
  ] },
  ' jumps over the ',
  { type : 'DescribedThing', children : [
    { type : 'Noun', children : [ { type : 'Word', children : [ '', 'dog' ] } ] }
  ] },
  '.'
] }
```

### Example 2

Running this:

```javascript
result = parser.parse('The quick brown duck jumps over the lazy oyster.');
```

will produce an object in `result` of the following form:

```javascript
{ type : 'Sentence', children : [
  'The ',
  { type : 'DescribedThing', children : [
    { type : 'Adjective', children : [ { type : 'Word', children : [ '', 'quick' ] } ] },
    { type : 'Adjective', children : [ { type : 'Word', children : [ ' ', 'brown' ] } ] },
    { type : 'Noun', children : [ { type : 'Word', children : [ ' ', 'duck' ] } ] }
  ] },
  ' jumps over the ',
  { type : 'DescribedThing', children : [
    { type : 'Adjective', children : [ { type : 'Word', children : [ '', 'lazy' ] } ] },
    { type : 'Noun', children : [ { type : 'Word', children : [ ' ', 'oyster' ] } ] }
  ] },
  '.'
] }
```

## <a name="ArithmeticExpressions"></a>Arithmetic Expressions

The following creates a parser which parses simple arithmetic expressions:

```javascript
parser = Iambic.compileParser(
  "Expression := Sum " +
  "Sum := Product (('+' || '-') Product)* " +
  "Product := Value (('*' || '/') Value)* " +
  "Value := /[0-9]+/ || '(' Expression ')'"
);
```

### Example 1

Running this:

```javascript
result = parser.parse('3+5');
```

will produce an object in `result` of the following form:

```javascript
{ type : 'Expression', children : [
  { type : 'Sum', children : [
    { type : 'Product', children : [ { type : 'Value', children : [ '3' ] } ] },
    '+',
    { type : 'Product', children : [ { type : 'Value', children : [ '5' ] } ] }
  ] }
] }
```

### Example 2

Running this:

```javascript
result = parser.parse('4-2*2');
```

will produce an object in `result` of the following form:

```javascript
{ type : 'Expression', children : [
  { type : 'Sum', children : [
    { type : 'Product', children : [ { type : 'Value', children : [ '4' ] } ] },
    '-',
    { type : 'Product', children : [
      { type : 'Value', children : [ '2' ] },
      '*',
      { type : 'Value', children : [ '2' ] }
    ] }
  ] }
] }
```
