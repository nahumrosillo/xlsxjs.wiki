# API

```javascript
/* async function
@param path: excel path
@param nameSheet: a excel can have various sheets
@param nameColumn
@param callback: callback function
*/
getColumn(path, nameSheet, nameColumn, callback);
```

```javascript
/* async function
@param path: excel path
@param nameSheet: a excel can have various sheets
@param nameColumn
@param valueRow: row position
@param callback: callback function
*/
getRow(path, nameSheet, nameColumn, valueRow, callback);
```

```javascript
/* Return content in JSON format. async function
@param path: excel path
@param nameSheet: a excel can have various sheets
@param callback: callback function
*/
getAll(path, nameSheet, callback);
```

```javascript
/* Return an array of values. async function
@param nameExcel: excel path
@param nameSheet: a excel can have various sheets
*/
getFirstRow(nameExcel, nameSheet);
```

```javascript
/* async function
@param data: array of array
@param header: first row
@param column: data array
*/
addColumn(data, header, column);
```

```javascript
/* async function
@param data: array of array
@param row: data array
*/
addRow(data, row);
```