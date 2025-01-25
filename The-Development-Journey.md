## Our Database-Structure Diagram

![image](https://github.com/user-attachments/assets/2a3b6937-a525-4413-bc22-45fdeda80683)

Link to our Miro Board: 
https://miro.com/app/board/uXjVLS4P3ls=/

## Branching

<img src="https://github.com/user-attachments/assets/17004c4a-c4ad-457f-a9a3-0338910abe93" width="900px" />


### Naming Conventions
- Feature branch: `feature/<ticketid>-<title>`
- Bugfix: `fix/<ticketid>-<title>`
- Release: `release/<version>`

**Example branch from ticket:**
`feature/430-implementing-language-file`

![Example Ticket](https://github.com/user-attachments/assets/f6a4b74e-6463-47a1-bf08-d4c8ae4073cd)

#### Sources
- [https://www.geeksforgeeks.org/how-to-naming-conventions-for-git-branches/](https://www.geeksforgeeks.org/how-to-naming-conventions-for-git-branches/)
- [https://graphite.dev/guides/git-branch-naming-conventions](https://graphite.dev/guides/git-branch-naming-conventions)

### Rules
The branches are protected by a GitHub ruleset. Changes to the `main` and `dev` branches can only be made via a pull request, which must be reviewed by at least two developers. There are also checks in place for testing, linting, and formatting that must pass before a pull request can be approved. Changes to the `main` branch are automatically published to the container registry.

## Testing
The backend of the application is supported by automated E2E tests as well as unit tests. Before a pull request can be approved, all tests must pass. Manually, the backend was tested using OpenAPI/Swagger. The test coverage for the backend is approximately 80%.

![image](https://github.com/user-attachments/assets/d618808e-1a27-466f-9fc7-521d41e2b224)
![image](https://github.com/user-attachments/assets/cee9ff34-484b-440f-b2d7-c38853f9ebfd)

