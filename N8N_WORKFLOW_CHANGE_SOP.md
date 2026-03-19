# n8n Workflow Change SOP (Flyers)

When there is a prompt/request for changes (fix/update) to an n8n workflow:

1) **Never edit the original workflow directly**.
2) In n8n, **duplicate** the original workflow.
3) Move the duplicated workflow into the **For Review** folder:
   - https://n8n.n-compass.online/projects/wM7OiYzTUTD36od2/folders/PeL89lQyTYkptEil/workflows
4) In git, **create a new branch first**, named after the change/fix (short, descriptive).
   - Examples:
     - `fix/respondio-contact-404`
     - `feat/add-store-mapper-rule`
     - `chore/refactor-enrichment-post`
5) Make changes on that branch, commit as needed.
6) **Open a Pull Request targeting `development`**.
7) **Do not push to `main`** (merges to main are done manually by Fratz).
