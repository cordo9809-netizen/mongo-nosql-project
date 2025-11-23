# MongoDB Dataset and Queries

## Sample JSON Dataset (products.json)

``` json
{
  "_id": "P101",
  "name": "Smartwatch Pro",
  "brand": "TechPro",
  "price": 299,
  "category_id": "C001",
  "specifications": {
    "color": "black",
    "connectivity": "Bluetooth"
  },
  "stock": [
    {"warehouse": "W1", "quantity": 120},
    {"warehouse": "W2", "quantity": 80}
  ],
  "created_at": "2025-01-15T10:00:00Z",
  "updated_at": "2025-01-15T12:00:00Z"
}
```

## MongoDB Queries

### Insertar documento

``` javascript
db.products.insertOne({
    _id: "P101",
    name: "Smartwatch Pro",
    brand: "TechPro",
    price: 299,
    category_id: "C001"
});
```

### Consultar documentos

``` javascript
db.products.find().limit(5);
```

### Actualizar documento

``` javascript
db.products.updateOne(
    { _id: "P1" },
    { $set: { price: 250 } }
);
```

### Eliminar documento

``` javascript
db.products.deleteOne({ _id: "P101" });
```

### Filtros

``` javascript
db.products.find({ category_id: "C001" });
db.products.find({ price: { $gt: 300 } });
db.products.find({ price: { $gte: 100, $lte: 300 } });
db.products.find({
    $or: [
        { brand: "TechPro" },
        { brand: "SmartLife" }
    ]
});
db.products.find({
    "stock.quantity": { $gt: 100 }
});
```

### Agregaciones

``` javascript
db.products.aggregate([
    { $group: { _id: "$category_id", total: { $count: {} } } }
]);

db.products.aggregate([
    { $group: { _id: null, promedio_precio: { $avg: "$price" } } }
]);

db.products.aggregate([
    { $group: {
        _id: "$brand",
        max_price: { $max: "$price" },
        min_price: { $min: "$price" }
    }}
]);

db.products.aggregate([
    { $unwind: "$stock" },
    { $group: {
        _id: "$_id",
        total_stock: { $sum: "$stock.quantity" }
    }}
]);
```
