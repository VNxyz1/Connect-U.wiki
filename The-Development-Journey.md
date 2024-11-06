## Branching

<img src="https://github.com/user-attachments/assets/0107f731-bbad-43f2-a2de-6e7cc71445cf" width="900px" />


### Naming Conventions
- Feature branch: `feature/[ticketid]-[title]`
- Bugfix: `fix/[ticketid]-[title]`
- Release: `release/[version]`

**Example branch from ticket:**
`feature/430-implementing-language-file`

![Example Ticket](https://github.com/user-attachments/assets/f6a4b74e-6463-47a1-bf08-d4c8ae4073cd)

### Rules
The branches are protected by a GitHub ruleset. Changes to the `main` and `dev` branches can only be made via a pull request, which must be reviewed by at least two developers. There are also checks in place for testing, linting, and formatting that must pass before a pull request can be approved. Changes to the `main` branch are automatically published to the container registry.
