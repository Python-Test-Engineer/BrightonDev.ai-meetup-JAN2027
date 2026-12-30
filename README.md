# Community Skills Exchange

A skills exchange site for our community. Members will be able to sign in, upload skills, and browse and download skills shared by other members.

The goal is to make useful community knowledge easy to contribute, find, reuse, and improve.

## Product direction

The intended member experience is:

1. Create an account or sign in.
2. Upload a skill with enough information for other members to understand what it does.
3. Browse or search the community collection.
4. Download a skill and use or adapt it.
5. Return to update a contribution or share what they learned.

The exact skill format, listing details, and exchange rules are decisions for the community.

## Login and access

The site will need a login system. Before choosing a sign-in method, decide:

- Who is eligible to create an account: anyone, invited members, or an existing community membership?
- Is signing in required to browse and download, or only to upload and manage contributions?
- What information should an account ask for?
- How should account recovery and account removal work?
- Should contributors be able to use a display name or share anonymously?
- Who can review reported content and handle account or contribution problems?

Do not treat a login as proof that a skill is accurate or that its contributor is an expert. Account identity, contribution review, and skill quality are separate questions.

## Skills and sharing

A contribution should help members understand what they are downloading and whether it fits their needs. The community should decide which information is required, such as:

- Name and summary.
- What the skill helps someone do.
- Author or credit.
- File format and any requirements.
- License or permission to reuse and adapt it.
- Version and update history.

Also decide whether members upload a single file or a package with supporting resources, and whether a contribution is visible to everyone or only signed-in members.

## Decisions to make with the community

- What counts as a skill for this exchange?
- Which file formats should the site accept and provide for download?
- Can members edit, adapt, or redistribute another member's skill?
- Are uploads published immediately or reviewed first?
- How can members report a problem or request an update?
- Who is responsible for removing outdated or inappropriate contributions?
- What would show us that members are finding and reusing skills?

See [What is a skill?](docs/what-is-a-skill.md) and [Questions for shaping the site](docs/questions.md) for discussion prompts.

## Current repository status

This repository currently contains a local MCP demo and facilitator materials. It is not yet the signed-in community website: account creation, authentication, member uploads, and member downloads have not been implemented.

The demo can record spoken submissions through MCP, suggest helper matches, create and revise skill files, and show a local room board. It is useful for exploring what the community wants from the exchange; it should not be presented as the finished site.

## Run the local demo

Requires Python 3.11+ and uv.

    uv sync
    uv run uvicorn skillswap.web:app --host 127.0.0.1 --port 8000

Open http://127.0.0.1:8000/ for the room board. The MCP endpoint is http://127.0.0.1:8000/mcp. See [client setup](docs/client-setup.md) to connect Codex or Pi.

The MCP tools support facilitator-led discovery:

- add_submission records what a person can teach and what they are stuck on.
- add_skill turns a tip into a SKILL.md file.
- find_helper suggests people to connect.
- improve_skill records feedback and checks a revision.
- approve_skill records a review decision.
- get_room_board shows the current room state.

## Project notes

- [Facilitator notes](docs/facilitator-notes.md)
- [Live build and discussion prompts](docs/live-build.md)
- [Skill quality and review](docs/skill-rubric.md)
- [Sample discovery skill](skills/sample-skill.md)

