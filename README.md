# hello34

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Online Shopping Store</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f5f5f5;
            margin: 0;
            padding: 0;
        }
        header {
            background: #111;
            color: #fff;
            padding: 20px;
            text-align: center;
        }
        .container {
            width: 90%;
            margin: auto;
            padding: 20px 0;
        }
        .products {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }
        .product-card {
            background: #fff;
            width: 250px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            overflow: hidden;
            text-align: center;
        }
        .product-card img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }
        .product-card h3 {
            margin: 10px 0;
        }
        .product-card p {
            font-size: 18px;
            color: #444;
        }
        .btn {
            display: inline-block;
            background: #111;
            color: white;
            padding: 10px 15px;
            margin: 10px 0 20px 0;
            border-radius: 4px;
            text-decoration: none;
        }
        .btn:hover {
            background: #333;
        }
    </style>
</head>

<body>
    <header>
        <h1>Online Shopping Store</h1>
    </header>

    <div class="container">
        <h2>Products</h2>

        <div class="products">
            
            <!-- Product 1 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/250x220" alt="Product 1">
                <h3>Product Name 1</h3>
                <p>$29.99</p>
                <a href="#" class="btn">Add to Cart</a>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/250x220" alt="Product 2">
                <h3>Product Name 2</h3>
                <p>$49.99</p>
                <a href="#" class="btn">Add to Cart</a>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/250x220" alt="Product 3">
                <h3>Product Name 3</h3>
                <p>$19.99</p>
                <a href="#" class="btn">Add to Cart</a>
            </div>

        </div>
    </div>

</body>
</html>
