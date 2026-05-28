* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Roboto', sans-serif;
    background-color: #f0f0f0;
}

/* HEADER */

header {
    background-color: #222;
    color: white;
    padding: 20px;
}

#main-title {
    text-align: center;
    margin-bottom: 20px;
}

/* NAV */

.nav-list {
    list-style: none;
    display: flex;
    justify-content: center;
    gap: 20px;
}

.nav-list a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

.nav-list a:hover {
    color: yellow;
}

/* BANNER */

.banner {
    text-align: center;
    padding: 40px;

    background-image: linear-gradient(to right, #4facfe, #00f2fe);

    color: white;
}

.banner img {
    margin-top: 20px;
    border-radius: 10px;
}

/* PRODUCTOS */

#productos {
    padding: 40px;
}

.productos-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-around;
    gap: 20px;
}

.card {
    width: 250px;
    background-color: white;
    padding: 20px;
    border: 2px solid #333;
    border-radius: 10px;
    text-align: center;
}

.card img {
    margin-bottom: 10px;
}

/* RESEÑAS */

#resenas {
    padding: 40px;
}

.grid-resenas {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
}

.resena {
    background-color: white;
    padding: 20px;
    border: 1px solid black;
}

/* CONTACTO */

#contacto {
    padding: 40px;
}

form {
    display: flex;
    flex-direction: column;
    gap: 10px;

    width: 50%;
}

input,
textarea {
    padding: 10px;
    font-size: 16px;
}

input[type="submit"] {
    background-color: #2196F3;
    color: white;
    border: none;
    cursor: pointer;
}

input[type="reset"] {
    background-color: #555;
    color: white;
    border: none;
    cursor: pointer;
}

/* FOOTER */

footer {
    background-color: #222;
    color: white;
    text-align: center;
    padding: 20px;
}

/* MEDIA QUERIES */

@media only screen and (max-width: 768px) {

    .productos-container {
        flex-direction: column;
        align-items: center;
    }

    .grid-resenas {
        grid-template-columns: 1fr;
    }

    form {
        width: 100%;
    }

    .nav-list {
        flex-direction: column;
        align-items: center;
    }

}