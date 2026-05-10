<html>
<html lang="en">
<h1>Angad Bhende</h1>
<h2>USN - CS25068</h2>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>City Central Library</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background-color: #f4f6f9;
            font-family: Arial, sans-serif;
        }

        .library-box {
            background: white;
            padding: 30px;
            margin-top: 50px;
            border-radius: 12px;
            box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.1);
        }

        h1 {
            text-align: center;
            color: #2c3e50;
            margin-bottom: 25px;
            font-weight: bold;
        }

        #searchBox {
            margin-bottom: 20px;
            border-radius: 8px;
        }

        table {
            border-radius: 10px;
            overflow: hidden;
        }

        thead {
            background-color: #34495e;
            color: white;
        }

        tbody tr:hover {
            background-color: #f1f1f1;
            transition: 0.3s;
        }

        .available {
            color: green;
            font-weight: bold;
        }

        .not-available {
            color: red;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <div class="container">
        <div class="library-box">

            <h1>City Central Library</h1>

            <input type="text" id="searchBox" class="form-control"
                placeholder="Search by Book Title or Author">

                        <table class="table table-bordered table-striped text-center">

                <thead>
                    <tr>
                        <th>Title</th>
                        <th>Author</th>
                        <th>ISBN</th>
                        <th>Availability</th>
                    </tr>
                </thead>

                <tbody id="bookTable">

                    <tr>
                        <td>The Alchemist</td>
                        <td>Paulo Coelho</td>
                        <td>9780062315007</td>
                        <td class="available">Available</td>
                    </tr>

                    <tr>
                        <td>Harry Potter</td>
                        <td>J.K. Rowling</td>
                        <td>9780439708180</td>
                        <td class="not-available">Not Available</td>
                    </tr>

                    <tr>
                        <td>Rich Dad Poor Dad</td>
                        <td>Robert Kiyosaki</td>
                        <td>9781612680194</td>
                        <td class="available">Available</td>
                    </tr>

                    <tr>
                        <td>Wings of Fire</td>
                        <td>A.P.J Abdul Kalam</td>
                        <td>9788173711466</td>
                        <td class="available">Available</td>
                    </tr>

                    <tr>
                        <td>The Great Gatsby</td>
                        <td>F. Scott Fitzgerald</td>
                        <td>9780743273565</td>
                        <td class="not-available">Not Available</td>
                    </tr>

                </tbody>
            </table>

        </div>
    </div>

        <script>

        let searchBox = document.getElementById("searchBox");
        let tableRows = document.querySelectorAll("#bookTable tr");

        searchBox.addEventListener("keyup", function () {

            let searchValue = searchBox.value.toLowerCase();

            tableRows.forEach(function (row) {

                let title = row.cells[0].textContent.toLowerCase();
                let author = row.cells[1].textContent.toLowerCase();

                if (title.includes(searchValue) || author.includes(searchValue)) {
                    row.style.display = "";
                }
                else {
                    row.style.display = "none";
                }

            });

        });

    </script>

</body>

</html>
