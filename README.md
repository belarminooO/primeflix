<a id="readme-top"></a>

<!-- PROJECT HEADER -->
<div align="center">
  <h1 align="center">PrimeFlix</h1>
  <p align="center">
    A React application to discover movies currently in theaters and keep a personal list of favorites.
    <br />
    <br />
    <a href="#about-the-project"><strong>Explore the Documentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/belarminooO/primeflix/issues">Report Bug</a>
    &middot;
    <a href="https://github.com/belarminooO/primeflix/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#how-it-works">How It Works</a></li>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#features">Features</a></li>
      </ul>
    </li>
    <li><a href="#lessons-learned">Lessons Learned</a></li>
    <li><a href="#getting-started">Getting Started</a></li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

<!-- ABOUT THE PROJECT -->
## About The Project

**PrimeFlix** is a single-page application to discover the movies currently in theaters. The data is real and comes from the TMDB API. Each movie has its own page with the synopsis, rating and a shortcut to search for its trailer, and the user can keep a personal list of favorites.

The goal of this project was to practice React with real data: routing, asynchronous requests, loading and error states, and persistence in the browser. The interface is written in Portuguese.

<div align="center">
  <a href="./docs/media/demo.mp4"><img src="./docs/media/demo.webp" alt="PrimeFlix: movies, details and favorites" width="800"></a>
  <br>
  <a href="./docs/media/demo.mp4"><strong>Watch the video demo »</strong></a>
</div>

### How It Works

```mermaid
flowchart LR
    H[Home] --> A[Axios instance]
    M[Movie page] --> A
    A --> T[(TMDB API)]
    H -- select a movie --> M
    M -- save --> L[(localStorage)]
    L --> F[Favorites]
    F -- details --> M
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
* [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* [![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
* [![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
* [![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)](https://axios-http.com/)
* [![TMDB API](https://img.shields.io/badge/TMDB_API-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)](https://developer.themoviedb.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Features

* **Now Playing**: Lists up to ten movies currently in theaters, fetched from the TMDB API.
* **Movie Details**: Shows the backdrop, synopsis and average rating of each movie.
* **Trailer Search**: Opens a YouTube search for the trailer of the selected movie.
* **Favorites List**: Saves and removes movies using `localStorage`, preventing duplicates.
* **Notifications**: Success and warning messages with React Toastify.
* **Error Handling**: Dedicated 404 page, and a redirect to the home page when a movie is not found.

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./docs/media/movie.png" alt="Movie details" width="390"><br><em>Movie details</em></td>
      <td align="center"><img src="./docs/media/favorites.png" alt="Favorites" width="390"><br><em>Favorites</em></td>
    </tr>
  </table>
</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- LESSONS LEARNED -->
## Lessons Learned

* **React Hooks**: Managing state and side effects with `useState` and `useEffect`.
* **Client-Side Routing**: Creating static, dynamic and fallback routes with React Router.
* **API Integration**: Requesting data with a shared Axios instance and handling loading and error states.
* **Browser Persistence**: Storing and reading structured data with `localStorage` and `JSON`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* **Node.js** and **npm** installed on your machine.

### Installation & Running Locally

1. **Clone the repository**:
   ```sh
   git clone https://github.com/belarminooO/primeflix.git
   ```

2. **Navigate to the project directory**:
   ```sh
   cd primeflix
   ```

3. **Install the dependencies**:
   ```sh
   npm install
   ```

4. **Start the development server**:
   ```sh
   npm run dev
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- USAGE -->
## Usage

1. **Browse Movies**: Open the home page and choose a movie.
2. **Save a Favorite**: Click **Salvar** on the movie page.
3. **Watch the Trailer**: Click **Trailer** to search for it on YouTube.
4. **Manage Favorites**: Open **Meus filmes** to view or remove saved movies.

> [!NOTE]
> This product uses the TMDB API but is not endorsed or certified by TMDB.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- CONTACT -->
## Contact

Belarmino Sacate

<img src="https://skillicons.dev/icons?i=linkedin" width="20" alt="LinkedIn"/> [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/)

<img src="https://skillicons.dev/icons?i=gmail" width="20" alt="Email"/> [belarmino.s.bs@gmail.com](mailto:belarmino.s.bs@gmail.com)

Project Link: [https://github.com/belarminooO/primeflix](https://github.com/belarminooO/primeflix)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* **Sujeito Programador** - For the [FullStack PRO](https://sujeitoprogramador.com/fullstackpro/) course, which guided this stage of my learning.
* **TMDB** - For the movie data and images.
* **React Toastify** - For the notifications.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
