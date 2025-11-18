# O*NET Entity Templates

This directory contains Next.js-style MDX templates for all O*NET entity types. Template filenames use square brackets `[Entity].mdx` to indicate they are templates, following Next.js conventions.

## Overview

The O*NET ontology system consists of 18 entity types organized into these categories:

### Core Occupation Data
1. **[Occupation].mdx** - Complete occupation profiles with skills, knowledge, tasks, wages, employment
2. **[Task].mdx** - Specific task statements performed in occupations

### Worker Characteristics
3. **[Skill].mdx** - Developed capacities that facilitate learning
4. **[Knowledge].mdx** - Organized sets of principles and facts
5. **[Ability].mdx** - Enduring attributes that influence performance
6. **[WorkStyle].mdx** - Personal characteristics affecting job performance
7. **[WorkValue].mdx** - Aspects of work important to worker satisfaction
8. **[Interest].mdx** - Preferences for work environments and outcomes (RIASEC)

### Work Context
9. **[WorkContext].mdx** - Physical and social work setting characteristics
10. **[Activity].mdx** - General work activities performed

### Tools & Technology
11. **[Technology].mdx** - Specific software/systems (e.g., PostgreSQL, Python)
12. **[Tool].mdx** - Generic equipment categories (e.g., Database, IDE)

### Career & Industry
13. **[Industry].mdx** - NAICS industry classifications
14. **[Wage].mdx** - Compensation data
15. **[Education].mdx** - Educational requirements
16. **[Experience].mdx** - Work experience levels
17. **[Training].mdx** - Training requirements
18. **[JobZone].mdx** - Preparation level categories (1-5)

## Architecture Pattern

### Embedded Relationships

All entity types use **embedded relationships** in frontmatter rather than separate join table files:

```yaml
---
occupation:
  skills:
    - name: Programming
      importance: 4.5
      level: 5.2
  knowledge:
    - name: ComputersAndElectronics
      importance: 4.5
---
```

**Benefits:**
- ✅ Simpler architecture
- ✅ No separate join table files needed
- ✅ All data in one place
- ✅ Easy to query and generate

### Template Structure

Each template follows this structure:

1. **Frontmatter** - YAML metadata with entity properties and relationships
2. **WikiInfoBox** - Right-floating info box with O*NET codes, NAICS codes, Wikipedia/Wikidata links
3. **Overview** - Key identifiers and classifications
4. **Characteristics** - Entity-specific attributes displayed with rich components
5. **Relationships** - Related entities with specialized table components
6. **Usage Examples** - TypeScript code showing Business-as-Code patterns
7. **Semantic Patterns** - Subject-predicate-Object relationship examples
8. **Resources** - External links to O*NET, BLS, Wikipedia
9. **License** - Attribution to O*NET 28.0 database

## Component Library

All templates use components from `/components/onet/`:

### Info Components
- `<WikiInfoBox/>` - Links to Wikipedia, Wikidata, O*NET based on entity identifiers

### Table Components
- `<SkillsTable/>` - Skills with importance and level ratings
- `<KnowledgeTable/>` - Knowledge areas with importance
- `<AbilitiesTable/>` - Abilities with importance and level
- `<ActivitiesTable/>` - Work activities with importance
- `<TasksList/>` - Task statements (bulleted list format)
- `<TechnologyTable/>` - Technology by category
- `<ToolsTable/>` - Tools by category
- `<WorkContextTable/>` - Work setting characteristics
- `<WorkStylesTable/>` - Personal characteristics
- `<WorkValuesTable/>` - Work satisfaction factors
- `<InterestsTable/>` - RIASEC interest scores
- `<WagesTable/>` - Wage percentiles (annual/hourly)
- `<EmploymentTable/>` - Current/projected employment
- `<IndustriesTable/>` - NAICS industries with percentages
- `<RelatedOccupationsTable/>` - Related O*NET-SOC codes

### Relationship Tables
- `<OccupationsBySkillTable/>` - Occupations requiring a skill
- `<OccupationsByKnowledgeTable/>` - Occupations requiring knowledge
- `<OccupationsByAbilityTable/>` - Occupations requiring ability
- `<OccupationsByActivityTable/>` - Occupations performing activity
- `<OccupationsByTaskTable/>` - Occupations with task
- `<OccupationsByTechnologyTable/>` - Occupations using technology
- `<OccupationsByToolTable/>` - Occupations using tool
- `<OccupationsByIndustryTable/>` - Occupations in industry

## Data Sources

### O*NET 28.0 Database
- **Skills**: 35 skill elements with importance and level ratings
- **Knowledge**: 33 knowledge areas with importance ratings
- **Abilities**: 52 ability elements with importance and level
- **Work Activities**: 41 generalized work activities
- **Tasks**: 19,000+ task statements across 923 occupations
- **Work Context**: 57 work setting characteristics
- **Work Styles**: 16 personal characteristics
- **Work Values**: 6 work value categories
- **Interests**: RIASEC model (6 interest areas)
- **Tools & Technology**: 20,000+ specific examples

### NAICS 2022
- **Industries**: 1,170 6-digit industry codes
- **Sectors**: 20 2-digit sector codes
- Integration via WikiData for Wikipedia links

## Usage Examples

### Using Templates to Generate Entities

```bash
# Generate all occupations from O*NET database
npm run generate:occupations

# Generate skills data
npm run generate:skills

# Generate complete ontology
npm run generate:all
```

### Creating Custom Entities

1. Copy the appropriate template from `/occupations/templates/`
2. Rename file (remove square brackets)
3. Fill in frontmatter with entity data
4. Adjust content sections as needed
5. All components work automatically via MDX

### Querying Entities

```typescript
import { $ } from 'sdk.do'

// Get entity
const dev = await $.Occupation.get('15-1252.00')

// Query relationships
const skills = await db.query(
  $.Occupation.requires.$.Skill,
  { where: { code: '15-1252.00' } }
)

// Semantic patterns
await $.Person.has($.Skill, { name: 'Programming' })
await $.Occupation.requires($.Knowledge, { name: 'ComputersAndElectronics' })
```

## Tool vs Technology Split

Following O*NET's dual structure:

**Tool** (tools.org.ai): Generic categories
- IDE
- Database
- TextEditor
- Compiler

**Technology** (tech.org.ai): Specific implementations
- Visual Studio Code
- PostgreSQL
- Vim
- GCC

This matches O*NET's "Tools and Technology.txt" file structure.

## File Naming Conventions

- **Occupations**: Use O*NET-SOC code (e.g., `15-1252.00.mdx`)
- **Skills/Knowledge/Abilities**: Use element ID (e.g., `2.B.5.a.mdx`)
- **Tasks**: Use generated task ID (e.g., `task-123456.mdx`)
- **Technologies**: Use slug (e.g., `postgresql.mdx`)
- **Tools**: Use slug (e.g., `database.mdx`)
- **Industries**: Use NAICS code (e.g., `5415.mdx`)

## Semantic Pattern: $.Subject.predicate.Object

All entities support semantic triple patterns:

```typescript
// Occupation patterns
$.Person.has.Occupation
$.Organization.offers.Occupation
$.JobPosting.describes.Occupation

// Skill patterns
$.Person.has.Skill
$.Occupation.requires.Skill
$.Course.teaches.Skill

// Task patterns
$.Person.performs.Task
$.Occupation.includes.Task
$.Workflow.automates.Task

// Industry patterns
$.Organization.operatesIn.Industry
$.Occupation.worksIn.Industry
```

## Future Entity Types

Planned additions:
- **Credential** - Certifications and licenses
- **Program** - Educational/training programs (CIP codes)
- **DWA** - Detailed Work Activities
- **JobFamily** - Occupation groupings
- **CareerPath** - Progression sequences

## License

Templates and documentation: MIT License

O*NET data: Public domain, sponsored by U.S. Department of Labor/ETA
NAICS data: Public domain, U.S. Census Bureau

## Resources

- [O*NET Online](https://www.onetonline.org/)
- [O*NET Resource Center](https://www.onetcenter.org/)
- [O*NET Data Dictionary](https://www.onetcenter.org/dictionary/)
- [NAICS Codes](https://www.census.gov/naics/)
- [RIASEC Interest Model](https://en.wikipedia.org/wiki/Holland_Codes)
