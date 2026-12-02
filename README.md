<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License: MIT][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>GeoTIFF Tile Server</h1>

  <p>
    <strong>TypeScript REST API that serves GeoTIFF XYZ raster tiles, VARI layers, and custom spectral indices on the fly.</strong>
  </p>

  <p>
    <a href="#about-the-project">About</a>
    &middot;
    <a href="#built-with">Tech Stack</a>
    &middot;
    <a href="#getting-started">Getting Started</a>
    &middot;
    <a href="#usage">Usage</a>
    &middot;
    <a href="#project-structure">Project Structure</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#environment-variables">Environment Variables</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

---

## About The Project

GeoTIFF Tile Server reads local `.tif` orthomosaics using `geotiff`, reprojects Web Mercator XYZ tile bounds via `proj4` and `global-mercator`, and encodes PNG tiles with `sharp`. Multi-file management (`GeoTiffManager`) caches opened raster datasets in memory with configurable TTL expiration (`CACHE_AGE_MINUTES`).

In addition to RGB tiles, the API evaluates vegetation and spectral indices (such as VARI and custom math expressions parsed at runtime) and maps scalar outputs to colormaps using `chroma-js`. Additional design notes are in [`Architecture.md`](Architecture.md).

### Built With

- [![TypeScript][typescript-shield]][typescript-url]
- [![Node.js][nodejs-shield]][nodejs-url]
- [![Express][express-shield]][express-url]
- [![Jest][jest-shield]][jest-url]
- [![ESLint][eslint-shield]][eslint-url]
- [![Prettier][prettier-shield]][prettier-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Getting Started

### Prerequisites

- Node.js 20+

### Installation

```bash
git clone https://github.com/alissonpef/geotiff_project.git
cd geotiff_project

# Copy environment template
cp .env.example .env

# Install dependencies
npm install
```

### Environment Variables

| Variable | Description | Required |
| :--- | :--- | :--- |
| `PORT` | HTTP server port (defaults to `3001`) | No |
| `DATA_DIR` | Directory containing `.tif` GeoTIFF files | Yes |
| `CACHE_AGE_MINUTES` | In-memory GeoTIFF cache TTL in minutes | No |
| `CORS_ORIGIN` | Allowed CORS origin | No |
| `DEFAULT_GEOTIFF` | Default `.tif` filename when `tiffId` is omitted | No |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

```bash
# Run in development mode (watch)
npm run dev

# Start server
npm start

# Run Jest unit tests
npm test

# Lint and format
npm run lint
npm run format
```

### Endpoints

| Method | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check status |
| `GET` | `/geotiffs` | List `.tif` files available in `DATA_DIR` |
| `GET` | `/geotiffs/loaded` | List currently cached GeoTIFF datasets |
| `POST` | `/geotiffs/load` | Preload a GeoTIFF file into cache |
| `DELETE` | `/geotiffs/:id` | Unload a GeoTIFF from cache |
| `GET` | `/tile/:z/:x/:y` | Serve RGB tile from `DEFAULT_GEOTIFF` |
| `GET` | `/tile/:tiffId/:z/:x/:y` | Serve RGB tile from a specific GeoTIFF |
| `GET` | `/vari/:z/:x/:y` | Serve VARI vegetation index tile |
| `GET` | `/vari/:tiffId/:z/:x/:y` | Serve VARI tile from a specific GeoTIFF |
| `GET` | `/index/list` | List supported spectral indices |
| `GET` | `/index/colormaps` | List available colormaps |
| `GET` | `/index/info/:indexName` | Retrieve metadata and formula for an index |
| `GET` | `/index/:z/:x/:y` | Serve spectral index tile from `DEFAULT_GEOTIFF` |
| `GET` | `/index/:tiffId/:z/:x/:y` | Serve spectral index tile from a specific GeoTIFF |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Structure

```text
├── assets/                 # Project logo
├── scripts/                # Manual tile and spectral index test scripts
├── src/
│   ├── config/             # Environment and app configuration
│   ├── controllers/        # GeoTIFF, tile, and spectral index controllers
│   ├── routes/             # Express route definitions
│   ├── services/           # GeoTIFF manager and tile rendering service
│   ├── types/              # TypeScript interfaces and types
│   ├── utils/              # Colormaps, expression parser, spectral indices, and Mercator math
│   └── index.ts            # Express server entrypoint
├── tests/                  # Jest test suite
├── .env.example            # Environment variables template
├── Architecture.md         # Architecture documentation
├── LICENSE                 # MIT License
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript compiler configuration
└── README.md               # Project documentation
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

Contributions are welcome. Follow the workflow below:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Run tests and linter checks to ensure everything passes
4. Commit your changes (`git commit -m 'feat: add xyz support'`)
5. Push to the branch (`git push origin feature/your-feature`)
6. Open a **Pull Request**

### Contributors

<a href="https://github.com/alissonpef/geotiff_project/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=alissonpef/geotiff_project" alt="Project Contributors" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## License

Distributed under the **MIT** License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contact

**Álisson Pereira Ferreira**

- Email: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repository: [https://github.com/alissonpef/geotiff_project](https://github.com/alissonpef/geotiff_project)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[contributors-shield]: https://img.shields.io/github/contributors/alissonpef/geotiff_project.svg?style=for-the-badge
[contributors-url]: https://github.com/alissonpef/geotiff_project/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/alissonpef/geotiff_project.svg?style=for-the-badge
[forks-url]: https://github.com/alissonpef/geotiff_project/network/members
[stars-shield]: https://img.shields.io/github/stars/alissonpef/geotiff_project.svg?style=for-the-badge
[stars-url]: https://github.com/alissonpef/geotiff_project/stargazers
[issues-shield]: https://img.shields.io/github/issues/alissonpef/geotiff_project.svg?style=for-the-badge
[issues-url]: https://github.com/alissonpef/geotiff_project/issues
[license-shield]: https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge
[license-url]: LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[typescript-shield]: https://img.shields.io/badge/TypeScript-5+-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[typescript-url]: https://www.typescriptlang.org/
[nodejs-shield]: https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white
[nodejs-url]: https://nodejs.org/
[express-shield]: https://img.shields.io/badge/Express-5.x-000000?style=for-the-badge&logo=express&logoColor=white
[express-url]: https://expressjs.com/
[jest-shield]: https://img.shields.io/badge/Jest-30.x-C21325?style=for-the-badge&logo=jest&logoColor=white
[jest-url]: https://jestjs.io/
[eslint-shield]: https://img.shields.io/badge/Linter-ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white
[eslint-url]: https://eslint.org/
[prettier-shield]: https://img.shields.io/badge/Formatter-Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black
[prettier-url]: https://prettier.io/
