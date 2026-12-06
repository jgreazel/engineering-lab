# engineering-lab

This is my personal learning lab. It collects small projects I built between 2021 and 2024 to try out a language, framework or pattern outside my day job. Most started from an official tutorial or codelab and then grew a bit in my own direction. None of it is production code. These projects used to live in separate repositories. I merged them here with `git subtree`, so each folder keeps its original commits and dates.

## Projects

| Project | Stack | Year | What it explored / one takeaway |
| :--- | :--- | :--- | :--- |
| [backend/goApi](backend/goApi) | Go, gorilla/mux | 2021 | My first Go program: an in-memory REST CRUD API for books, with comments comparing Go structs and slices to Java. |
| [backend/mockUsersApi](backend/mockUsersApi) | C#, ASP.NET Core (.NET 7), Dapper, SQL Server, Azure Pipelines | 2024 | Trying out CI/CD for database changes. The pipeline finds `.sql` files that changed in the last commit and runs them during deploy. The API calls a stored procedure through Dapper. |
| [backend/sandwich](backend/sandwich) | C#, .NET 8, WorkflowCore | 2024 | A toy "make a PB&J" component that builds a process from small steps with the WorkflowCore engine, to learn how workflow engines are put together. |
| [frontend/my-first-gatsby-site](frontend/my-first-gatsby-site) | Gatsby, React, MDX, Ant Design | 2021 | The official Gatsby tutorial (MDX blog posts, GraphQL page queries, `gatsby-plugin-image`), then the start of a portfolio site on a `wip/portfolio` branch. |
| [frontend/nextjs-blog](frontend/nextjs-blog) | Next.js, React 17 | 2022 | The "Learn Next.js" tutorial: file-based routing, Markdown posts and static generation compared with server-side rendering. |
| [fullstack/blog](fullstack/blog) | Ruby on Rails 7.1 | 2024 | Rails "Getting Started": an `Article` model with a migration, controller and views. |
| [fullstack/ruby_proto](fullstack/ruby_proto) | Ruby on Rails 7.1 | 2024 | A second Rails app with full create, read, update and delete for articles, including a shared form partial. |
| [mobile/cortar](mobile/cortar) | React Native, Expo, TypeScript, React Navigation, Apollo Client | 2021 | My own concept: a booking app for salon clients and stylists. Built navigation stacks, a booking flow kept in React context, and screens fed by mocked data, then switched them to a local GraphQL API. |
| [mobile/friendly_chat](mobile/friendly_chat) | Dart, Flutter | 2022 | The Flutter "friendly chat" codelab: a chat UI with animated message entry that uses Material or Cupertino widgets depending on the platform. |
| [katas/JavaScript30](katas/JavaScript30) | Vanilla JS, HTML, CSS | 2021 | Days 1 to 9 of Wes Bos's [JavaScript30](https://javascript30.com) course: DOM events, CSS variables, array methods and canvas. **Course material, not my original work.** See the attribution below. |

## Layout

```
backend/    APIs and service-side experiments (Go, .NET)
frontend/   static-site and React framework tutorials
fullstack/  server-rendered web apps (Rails)
mobile/     React Native and Flutter apps
katas/      guided exercise courses
```

Each folder still has its own README and build files. Run a project from inside its folder.

## History and attribution

- Commit history comes from the original repositories (`jgreazel/<name>`). Each project arrives through one `Import <name> ...` merge commit. Its original commits, with their real dates, sit on the merge's second parent, so `git log <merge-sha>^2` lists them. The "Commits" view on GitHub also shows them in date order.
- `ruby-blog` is not imported separately. Its only commit is also the first commit of `fullstack/blog`, so that history is already here.
- **JavaScript30** began as a fork of [wesbos/JavaScript30](https://github.com/wesbos/JavaScript30). It holds only my own commits (my solutions in each lesson's `index-START.html`), on top of a snapshot of the course's starter and solution files for days 1 to 9. The upstream contributor history, lessons 10 to 30 and the course video files are not included. That course content belongs to Wes Bos and follows the original course's terms, not this repository's license.

## License

[MIT](LICENSE) for my own code. `katas/JavaScript30` is the exception described above.
