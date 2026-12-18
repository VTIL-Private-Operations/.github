# VTIL Private Operations

This organization hosts the internal VTIL platform repositories: services, client libraries, engine components, websites, and shared infrastructure.

### Repositories

- **Web API platform** - OWIN Web API 2 self-host services and shared HTTP/service-discovery libraries.
- **Libraries** - shared client and platform libraries published as NuGet packages to this organization's GitHub Packages feed (`https://nuget.pkg.github.com/VTIL-Private-Operations/index.json`).
- **Websites** - platform websites, admin sites, and static content.
- **Engine** - engine, runtime, and scheduling components.
- **Infrastructure** - CI/CD, build automation, and deployment tooling.

### Access

Repository access is managed through GitHub teams. A repository is visible to and writable by members of the team that owns it; request access through your team maintainer.

### Building

- All repositories build on GitHub Actions with warnings treated as errors.
- Restores use the organization's GitHub Packages feed with `GITHUB_TOKEN`.
