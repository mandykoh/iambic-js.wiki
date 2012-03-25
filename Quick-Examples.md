* [Quick Brown Fox](#QuickBrownFox)
* [Arithmetic Expressions](#ArithmeticExpressions)
* [Error Handling](#ErrorHandling)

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

## <a name="ErrorHandling"></a>Error Handling

When Iambic-JS encounters a parse error, an exception will be thrown, and the `bestParse` property of the exception will contain Iambic-JS's best attempt at determining the parse tree.

The following creates a simple example parser:

```javascript
parser = Iambic.compileParser(
  "A := B C " +
  "B := 'b' " +
  "C := 'c'"
);
```

### Example

Running this:

```javascript
try {
  parser.parse('dc');
}
catch (e) {
  result = e.bestParse;
}
```

will produce an object in `result` of the following form:

```javascript
{ type: 'A', children: [
  { type: 'B', children: [ { missing: true, children: [ '' ] } ] },
  { type: 'C', children: [ { lenient: true, children: [ 'd', 'c' ] } ] }
] }
```

The `missing` property indicates that a token which was expected was determined to be missing, and the `lenient` property indicates that the token contains some other found text before matching the expected text (in this case, 'd' before 'c' was found).