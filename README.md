![Job Search — FULL-STACK LEARNING PROJECT](docs/portfolio/cover.svg)

# Job Search | Full-Stack Learning Project

`React` &nbsp; `Spring Boot` &nbsp; `MongoDB`

A full-stack learning project with nested Spring/MongoDB job listing API and React UI, plus a separate root JavaScript application.

[Explore the source](#explore-the-source) · [Local development](#local-development) · [Portfolio](https://github.com/regvedpande)

---

## At a glance

| Learning project | What to explore |
| :--- | :--- |
| **Spring job listing API** | React UI |
| **MongoDB data** | See the implementation and project-specific notes below. |

## Explore the source

- [`SpringMongoDB-main/SpringMongoDB-main`](SpringMongoDB-main/SpringMongoDB-main)
- [`UISpringMongodb-main/UISpringMongodb-main`](UISpringMongodb-main/UISpringMongodb-main)
- [`src`](src)
- [`package.json`](package.json)

## Local development

```bash
cd SpringMongoDB-main/SpringMongoDB-main
./mvnw spring-boot:run
# In a separate terminal from the repository root:
cd UISpringMongodb-main/UISpringMongodb-main
npm ci
npm start
```

Set `MONGODB_URI` to your own MongoDB connection URI in the local environment before starting the backend. Optionally set `MONGODB_DATABASE` (defaults to `telusko`). Do not commit database credentials. Atlas-specific search queries may require Atlas configuration. Tutorial-derived package names remain in the source; the project does not claim original authorship of upstream example code. Tracked generated dependencies need future repository cleanup.

---

<sub>Regved Pande · [Engineering portfolio](https://github.com/regvedpande)</sub>
