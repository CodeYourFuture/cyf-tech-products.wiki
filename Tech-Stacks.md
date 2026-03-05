| Category | Technology | [Monoco](https://github.com/CodeYourFuture/monoco) | [Class Planner](https://github.com/CodeYourFuture/classPlanner) | [CYF API](https://github.com/CodeYourFuture/cyf-api) | [Dashboard](https://github.com/CodeYourFuture/dashboard) | [Volunteer Form](https://github.com/CodeYourFuture/cyf-forms) | [Intro to Digital](https://github.com/CodeYourFuture/application-process) | [Good PR](https://github.com/CodeYourFuture/good-pr) | [GitBot](https://github.com/CodeYourFuture/gitbot) | [Student Emails](https://github.com/CodeYourFuture/students-emails) | [_Rainbird_](https://github.com/CodeYourFuture/project-rainbird)<sup>4</sup> |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Language** |
| | JavaScript | | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | | ✅ | ✅ |
| | TypeScript | ✅ | ✅ <sup>1</sup> | | | | | | ✅ | ✅ |
| **Library**/**Framework** |
| | Express | | ✅ | ✅ | | | | | | | ✅ |
| | React | ✅ | ✅ | | ✅ | ✅ | ✅ | ✅ | | | ✅ |
| | Create React App | | | | ✅ <sup>2</sup> | | |
| | React Router | ✅ | ✅ | | ✅ | ✅ | ✅ | | | | ✅ |
| | Redux | | | | ✅ | ✅ | ✅ |
| | Next.js | | | | | | | ✅ | | | | 
| | Vite | ✅ | ✅ | | | ✅ | ✅ |
| | Babel | | | ✅ | | | | | | | ✅ |
| | Webpack | | | | | | | | | | ✅ |
| **Database** | | **Monoco** | **Class Planner** | **CYF API** | **Dashboard** | **Volunteer Form** | **Intro to Digital** | **Good PR** | **GitBot** | **Student Emails** | _**Rainbird**_ |
| | Postgres (AWS RDS) | ✅ | | | | | | ✅ | | | ✅ |
| | MongoDB (Atlas) | | ✅ | ✅  
| | DynamoDB | | | | | | | | | ✅ |
| **ORM** |
| | Mongoose | | ✅ | ✅ |
| | Prisma | | | | | | | ✅ 
| | Knex | | | | | | | | | | ✅ |
| **Integrations** |
| | GitHub OAuth | ✅  | ✅ | ✅ |
| | GitHub API | | | | | | | ✅ | ✅ |
| | Slack | | | | | | | | ✅ |
| | AWS SES | | ✅ | ✅ | | | | | | ✅ |
| | AWS S3 | | | ✅ | | | | | | ✅ |
| | Google Sheets | | | | | | | ✅ <sup>7</sup> |
| | Pulse (scheduler) | | ✅ | ✅ |
| **Testing**<br>_% coverage_ | | **Monoco** | **Class Planner** | **CYF API** | **Dashboard** | **Volunteer Form** | **Intro to Digital** | **Good PR** | **GitBot** | **Student Emails** | _**Rainbird**_ |
| | Vitest | ✅ | ✅<br>_~80%_<sup>9</sup> | | | | ✅<br>_~50%_ | ✅ <sup>10</sup> | ✅<br>_~93%_ |
| | Jest | | | ✅<br>_~47%_ | ✅<br>_~25%_ | ✅<br>_~17%_ | ✅<br>_~33%_ | | | ✅ |
| | Cypress | | ✅<br>_~80%_<sup>9</sup> | | | ✅ | ✅ <sup>8</sup> |
| | Playwright | ✅ | ✅ <sup>3</sup> |
| | LocalStack | | ✅ | ✅ |
| | Testcontainers | | ✅ |
| **CI/CD** |
| | GitHub Actions | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | | ✅ |
| | CircleCI<sup>5</sup> | 
| **Deployment**/**Hosting** |
| | K8s on EC2 | | ✅ | ✅ | | | | ✅ | | | ✅ |
| | Netlify | | | | | | | | ✅ <sup>6</sup> | |
| | AWS Lambda | | | | | | | | | ✅ |
| | AWS S3 & CloudFront | ✅ | | | ✅ | ✅ | ✅ | | | | |


### Notes

1. Only in the `staging-tracker` workspace
2. We [intend to](https://github.com/CodeYourFuture/cyf-tech-products/blob/adr/0002-migrate-from-cra-to-vite/docs/decisions/0002-migrate-from-cra-to-vite.md) migrate these to Vite
3. Only for a few container smoke tests
4. Not currently active
5. ~We intend to migrate these to GitHub Actions~ - Done!
6. Netlify Functions, similar to AWS Lambda
7. Temporary feature for sideloading data
8. But they haven't changed in 6 years, don't run in CI and seem to be totally ignored
9. Combined Vitest and Cypress
10. Don't seem to be running in CI