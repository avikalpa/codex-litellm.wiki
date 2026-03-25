# Agent Architecture & Development Guide

This document outlines the development methodology, agent roles, and operational protocols used in the codex-litellm project. It serves as a reference for understanding how the project is maintained, tested, and improved over time.

## Project Philosophy

### Patch-Based Development

The codex-litellm project follows a **patch-philosophy** inspired by GrapheneOS:

- **Minimal Fork**: We maintain a clean patchset against upstream `openai/codex` rather than a full fork
- **Reproducible Builds**: Every change is captured in `stable-tag.patch` for easy rebase to new upstream releases
- **Binary Compatibility**: The patched binary ships as `codex-litellm` alongside the upstream `codex` binary
- **Continuous Integration**: Automated builds ensure patches remain functional across platforms

### Multi-Agent Collaboration

The project is designed to be maintainable by multiple AI agents working together:

- **Primary Agent (Codex)**: Handles day-to-day implementation, debugging, and patch maintenance
- **Secondary Agent (Gemini)**: Provides strategic analysis, planning support, and code review when requested
- **Human Oversight**: Final decision-making, testing validation, and release management

## Development Workflow

### Daily Operations

1. **Morning Review**
   - Read `TASK.md` for current sweep notes and journaling context
   - Review `docs/TODOS.md` for priority tasks
   - Check recent build status and test results

2. **Task Execution**
   - Pick next actionable item from TODO list
   - Work in focused milestones (bug fix, feature slice, documentation)
   - Test changes in isolated environment using `CODEX_HOME` isolation

3. **Validation & Commit**
   - Run `cargo build --bin codex` after any code changes
   - Regenerate `stable-tag.patch` before committing
   - Follow commit guidelines in `docs/COMMITTING_NOTES.md`

### Testing Strategy

#### Environment Isolation

Always use workspace-local testing:

```bash
export CODEX_HOME=$(pwd)/test-workspace/.codex
./setup-test-env.sh
```

This prevents contamination of user configuration and ensures reproducible tests.

#### Test Types

1. **Unit Tests**: `cargo test -p codex-tui` for TUI components
2. **Integration Tests**: End-to-end workflow validation
3. **Snapshot Tests**: `cargo insta test` for UI regression prevention
4. **Manual Tests**: Real-world scenario validation

#### Debugging Protocol

When investigating issues:

1. Start from clean state: `git reset --hard HEAD` in `codex/`
2. Apply latest patch: `git apply ../stable-tag.patch`
3. Build debug version: `cargo build` in `codex/codex-rs`
4. Reproduce issue with debug binary
5. Add logging/telemetry as needed
6. Validate fix before regenerating patch

## Technical Architecture

### Core Components

#### 1. LiteLLM Integration Layer

```rust
// Core integration points
codex_common::litellm          // High-level LiteLLM operations
codex_core::config::mod.rs     // Configuration management
chat_completions.rs           // Request/response handling
```

#### 2. Caching Infrastructure

- **Tier-0**: Pre-proxy canonicalization and hashing
- **Tier-1**: Redis literal cache via LiteLLM
- **Tier-2**: Semantic cache with high-fidelity embeddings
- **Tier-3**: Provider-side prompt/KV caching

#### 3. Observability Stack

```toml
[telemetry]
dir = "logs"
max_total_bytes = 104857600

[telemetry.logs.debug]
enabled = true

[telemetry.logs.session]
file = "codex-litellm-session.jsonl"
```

#### 4. Configuration Management

```toml
[general]
model_provider = "litellm"
context_length = 130000

[litellm]
api_base = "http://your-litellm-proxy:4000"
api_key = "your-api-key"
```

### Patch Management

#### Generating Patches

```bash
# From within codex/ directory
git diff rust-v0.53.0 > ../stable-tag.patch
```

#### Applying Patches

```bash
cd codex/
git checkout rust-v0.53.0
git apply ../stable-tag.patch
```

#### Critical Rules

- **Never use `build.sh` during development** - it destroys manual changes
- **Always regenerate `stable-tag.patch` after code changes**
- **Include configuration helpers in patch when adding new features**
- **Test on clean checkout before committing**

## Agent Roles & Responsibilities

### Primary Agent (Codex)

**Daily Responsibilities:**
- Patch maintenance and application
- Bug fixes and feature implementation
- Build system management
- Documentation updates
- Test suite execution

**Specializations:**
- Rust development and debugging
- LiteLLM API integration
- Cross-platform compatibility
- Performance optimization

### Secondary Agent (Gemini)

**On-Demand Responsibilities:**
- Strategic planning and architecture review
- Code review and optimization suggestions
- Documentation quality assessment
- Risk analysis and mitigation strategies

**Specializations:**
- High-level system design
- Cost optimization analysis
- Security assessment
- User experience optimization

### Human Oversight

**Final Decision Points:**
- Release approval and versioning
- Security vulnerability assessment
- Breaking change evaluation
- Community feedback integration

## Operational Protocols

### Error Handling

1. **Graceful Degradation**: Always provide fallback behavior
2. **Clear Error Messages**: Include context and actionable steps
3. **Comprehensive Logging**: Capture sufficient detail for debugging
4. **User Notification**: Inform users of workarounds and fixes

### Performance Standards

1. **Response Time**: Keep LiteLLM requests under 10 seconds when possible
2. **Memory Usage**: Monitor and limit memory growth in long-running sessions
3. **Cache Efficiency**: Target >70% hit rate across all cache tiers
4. **Build Times**: Maintain reasonable compilation times for developers

### Security Considerations

1. **API Key Protection**: Never log or expose API keys
2. **Input Validation**: Sanitize all user inputs and tool outputs
3. **Rate Limiting**: Respect provider rate limits and implement backoff
4. **Audit Trail**: Maintain logs for security and compliance

## Communication Patterns

### Internal Agent Communication

- **Task Handoff**: Clear context transfer via `TASK.md` updates
- **Status Updates**: Regular progress reporting through TODO completion
- **Blocker Notification**: Immediate escalation when blocked by external factors

### External Communication

- **Issue Tracking**: Use GitHub issues for bug reports and feature requests
- **Documentation**: Keep `docs/` and wiki in sync with code changes
- **Release Notes**: Maintain comprehensive changelog for each release

## Continuous Improvement

### Metrics Tracking

- **Build Success Rate**: Monitor CI/CD pipeline reliability
- **Test Coverage**: Maintain comprehensive test coverage
- **Performance Benchmarks**: Track response times and resource usage
- **User Feedback**: Collect and analyze community input

### Process Refinement

- **Regular Retrospectives**: Review and improve development processes
- **Tooling Updates**: Evaluate and adopt new development tools
- **Documentation Updates**: Keep documentation current with code changes
- **Knowledge Sharing**: Document learnings for future reference

## Emergency Procedures

### Patch Recovery

When `stable-tag.patch` becomes invalid:

1. Check git reflog for lost commits: `git reflog`
2. Cherry-pick lost changes onto correct branch
3. Regenerate patch from clean checkout
4. Update recovery documentation

### Build Failures

When automated builds fail:

1. Check build logs for specific error patterns
2. Identify if it's upstream compatibility issue
3. Create minimal reproduction case
4. Implement fix and test across platforms

### Security Incidents

For security vulnerabilities:

1. Immediately assess impact and scope
2. Implement temporary mitigation if needed
3. Coordinate disclosure timeline with stakeholders
4. Develop and test comprehensive fix
5. Coordinate security release

---

## Documentation Milestones

### 2025-11-03 - Major Wiki Documentation Overhaul

**Commit**: `b8e19f4` - "Major wiki documentation milestone - comprehensive documentation overhaul"

This milestone represents a significant advancement in the project's documentation maturity:

#### New Comprehensive Documentation Created

1. **Agent Architecture Guide (AGENTS.md)** - Complete development methodology and operational framework
2. **Project Roadmap (TODOS.md)** - Strategic planning and feature tracking system
3. **Production Deployment Patterns (Production-Patterns.md)** - Enterprise-grade deployment strategies
4. **Monitoring & Observability Guide (Monitoring-Guide.md)** - Complete operational monitoring stack

#### Enhanced Existing Documentation

- **Home.md**: Restructured with improved audience targeting and four-tier caching overview
- **Configuration Guide**: Added production optimizations, cost strategies, and multi-region patterns
- **Navigation**: Reorganized sidebar with logical grouping and improved user experience

#### Impact Assessment

This documentation overhaul achieved:

- **Professional Maturity**: Enterprise-ready documentation for production deployments
- **Developer Experience**: Clear onboarding, development workflow, and contribution guidelines
- **Operational Excellence**: Comprehensive monitoring, deployment, and troubleshooting procedures
- **Community Resources**: Structured approach serving multiple audience types effectively

#### Technical Achievements

- **1,834 lines** of new, high-quality documentation
- **7 files** enhanced or created across the wiki
- **Complete coverage** from basic usage to enterprise operations
- **Consistent formatting** and professional presentation standards

#### Future Maintenance

Documentation updates should follow the established patterns:
- Maintain the multi-tier architecture (Getting Started → Performance → Operations → Support)
- Include practical examples and production-ready configurations
- Provide clear success metrics and troubleshooting guidance
- Update roadmap progress in TODOS.md as features are completed

This milestone establishes a solid foundation for the project's continued growth and adoption by both individual users and enterprise teams.

---

This architecture ensures that the codex-litellm project remains maintainable, reliable, and responsive to user needs while providing a clear framework for multi-agent collaboration and continuous improvement.
## README And Release Notes Contract

- Treat `README.md` as the primary user-facing manual, product pitch, and first proof of software quality.
- Treat the changelog (`CHANGELOG.md` or the repo's established changelog path) as the second marketing surface and the source of curated release notes.
- When user-visible behavior changes, update the README and changelog in the same workstream instead of letting them drift.
- Release pages should reuse the relevant curated changelog entry rather than autogenerated notes whenever the forge or hosting platform supports custom release bodies.
- Keep examples concrete, user-facing, and pasteable; avoid release notes that only describe internal refactors.