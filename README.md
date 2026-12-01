# TechyBlogs

TechyBlogs is an independent digital publication covering technology, education, and Kashmir. The application combines public reading pages with an editorial workspace for drafting, reviewing, and publishing stories. [Visit TechyBlogs](https://www.techyblogging.in/).

## Architecture

```mermaid
flowchart LR
    Writer["Writer · Newsroom editor"] --> Posts["Next.js post routes"]
    Editor["Editor · Review and publish"] --> Workflow["Next.js workflow route"]
    Posts --> Service["Editorial service"]
    Workflow --> Service
    Service --> Mongo["MongoDB · Posts and revisions"]
    Mongo --> Public["Public article, section, and search routes"]
    Public --> Reader["Reader"]
```

The Next.js App Router serves the public pages and the newsroom. Route handlers use Mongoose to read and write MongoDB. The editorial service validates state transitions and publication requirements and records revisions. Public routes surface published stories through sections, search, and article pages.

## Local development

Use Node.js 22 or later and a MongoDB instance you can write to. Set these values in `.env.local` for an isolated development database.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/techyblogs_dev
JWT_SECRET=replace_with_a_long_random_value
DEFAULT_ADMIN_EMAIL=editor@example.test
DEFAULT_ADMIN_PASSWORD=replace_with_a_unique_dev_password
DEFAULT_ADMIN_DOB=1990-01-01
```

```bash
npm ci
npm run dev
```

Open the [public site](http://localhost:3000/) or the [newsroom sign-in](http://localhost:3000/admin/login). The local bootstrap creates the configured development admin on the first database connection and prints its sign-in token to the development console. Cloudinary credentials enable uploads. You can use an existing image URL to try the editorial workflow without an upload.

## Follow an article through the code

1. Write or update the story in the [newsroom editor](src/components/admin/BlogEditor.jsx). The [posts route](src/app/api/posts/route.js) creates the initial draft.
2. Submit a status change through the [workflow route](src/app/api/posts/%5Bid%5D/workflow/route.js). The [editorial service](src/lib/services/editorial.service.js) checks the role, allowed transitions, and publication requirements.
3. Inspect the [post model](src/lib/models/post.model.js) for the stored state and revision history. The [article page](<src/app/(public)/blog/[slug]/page.js>) renders a published story, and the [search route](src/app/api/search/route.js) makes it discoverable.
