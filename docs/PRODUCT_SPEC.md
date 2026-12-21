# Hookd — Product Specification

## Product intent
Hookd is an AI skill tooling prototype. The repository includes a nested planning/skill workspace and a Next.js web application. The skill profile describes workflows that transform code, design descriptions, client briefs and mixed inputs into structured UI direction, code and iteration guidance.

## Primary user journey to validate
1. Provide a project brief or supported input.
2. Select or define a skill/instruction profile.
3. Review the generated implementation guidance.
4. Iterate on the output and retain project context.
5. Export or apply generated code only after human review.

This is a product direction derived from the skill profile; verify each step against the current application before treating it as shipped.

## Non-goals without explicit design
- Unrestricted execution of imported skills or arbitrary code.
- Treating prompt content as trusted system instructions.
- Automatic deployment or modification of customer systems without approval.

## Acceptance
Define supported skill format, import validation, versioning, permissions, execution boundaries, output review and error recovery. Test malicious or malformed skill instructions.
