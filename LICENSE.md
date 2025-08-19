<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">



    <title>tabel </title>


    <style>
        body {
            font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
            padding: 20px;
        }

        h1 {
            text-align: center;

        }

        table {
            width: 100%;
            border: 1px solid;
            border: none;
            text-align: left;


        }

        th,
        td {
            padding: 10px;
            border: 1px solid;
        }

        th {
            background: cornflowerblue;
        }



        .sagar {
            width: 100%;
            overflow-x: auto;


        }

        @media (max-width:600px) {

            table,
            thead,
            tbody,
            tr,
            th,
            td {
                display: block;

            }

            thead {
                display: none;

            }

            td::before {
                content: attr(data-label);
                font-weight: bold;


            }

            td {
                display: flex;
                justify-content: space-between;
                padding: 10px;
            }

        }
    </style>
</head>

<body>

    <h1> tabel </h1>

    <div class=" sagar ">

        <table>
            <thead>
                <tr>
                    <th>I</th>
                    <th>Name </th>
                    <th> pawsowrd </th>
                    <th> email </th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td data-label="id"> 1</td>
                    <td data-label=" name ">sagar</td>
                    <td data-label="pawsoerd"> 124</td>
                    <td data-label="email"> sagar@</td>

                </tr>

                <tr>
                    <td data-label="id"> 1</td>
                    <td data-label=" name ">sagar</td>
                    <td data-label="pawsoerd"> 124</td>
                    <td data-label="email"> sagar@</td>

                </tr>
                <tr>
                    <td data-label="id"> 1</td>
                    <td data-label=" name ">sagar</td>
                    <td data-label="pawsoerd"> 124</td>
                    <td data-label="email"> sagar@</td>

                </tr>
                <tr>
                    <td data-label="id"> 1</td>
                    <td data-label=" name ">sagar</td>
                    <td data-label="pawsoerd"> 124</td>
                    <td data-label="email"> sagar@</td>

                </tr>
            </tbody>
        </table>

    </div>
</body>

</html>
