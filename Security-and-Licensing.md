# Security, Data Provenance and Licenses

```mermaid
flowchart TB
    Local["Local project and datasets"] --> Python["Isolated virtual environment"]
    Hub[("External Hugging Face model hub")] --> Python
    Python --> Disk["Local adapter outputs"]
    User["Developer-supplied credentials (if needed)"] -.-> Hub
    Python --> Boundary["No production API / no inference service"]
    Zip["Bundled data.zip with unverified provenance"] -. "Review before publishing" .-> Local
```

- Never commit Hugging Face tokens, `.env`, CUDA credentials, or private model outputs. Use environment variables and scoped tokens if authentication is required.
- The original archive includes movie-themed Q&A, Wikipedia-derived text, and other data whose rights have **not** been independently verified. Review copyright, licensing, origin, and privacy before publishing that archive publicly.
- Model weights are downloaded separately and are subject to each checkpoint's model-card license.
- Small demonstrations can memorize data; never expose sensitive content in fine-tuning data.
- This project has no production authentication, model serving API, red-teaming pipeline, or access controls. It is an educational training repository.
- The project does not automatically publish anything to GitHub. The publishing script requests confirmation and only writes Wiki Markdown pages to the Wiki Git remote.
