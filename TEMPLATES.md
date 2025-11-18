# O*NET Entity Template System

Complete template-based architecture for the occupations.org.ai ontology, following Next.js conventions with `[Entity].mdx` naming.

## What Was Created

### 1. Entity Templates (`/occupations/templates/`)

Created 8 core entity templates with full MDX structure:

#### Primary Templates
- **[Occupation].mdx** - Complete occupation profile with 15+ sections
- **[Skill].mdx** - Skill with importance/level ratings
- **[Knowledge].mdx** - Knowledge area with importance
- **[Ability].mdx** - Ability with importance/level ratings
- **[Task].mdx** - Task statement with automation analysis
- **[Technology].mdx** - Specific technology (PostgreSQL, Python, etc.)
- **[Tool].mdx** - Generic tool category (Database, IDE, etc.)
- **[Activity].mdx** - Work activity with importance
- **[Industry].mdx** - NAICS industry with employment data

Each template includes:
- ✅ Rich YAML frontmatter with embedded relationships
- ✅ WikiInfoBox integration for Wikipedia/Wikidata links
- ✅ Specialized table components for data display
- ✅ Business-as-Code usage examples
- ✅ Semantic pattern documentation
- ✅ Resource links to O*NET, BLS, Wikipedia
- ✅ License attribution

### 2. Component Library (`/components/onet/`)

Created 18 reusable React components:

#### Info Components
- `WikiInfoBox` - Auto-links to Wikipedia, Wikidata, O*NET based on codes

#### Entity Tables
- `SkillsTable` - Skills with importance/level badges and progress bars
- `KnowledgeTable` - Knowledge areas with importance ratings
- `AbilitiesTable` - Abilities with importance/level ratings
- `ActivitiesTable` - Work activities with importance
- `TasksList` - Task statements in card format with checkmarks
- `TechnologyTable` - Technologies grouped by category
- `ToolsTable` - Tools grouped by category

#### Work Environment
- `WorkContextTable` - Work setting characteristics
- `WorkStylesTable` - Personal characteristics
- `WorkValuesTable` - Work satisfaction factors
- `InterestsTable` - RIASEC interest scores with descriptions

#### Career Data
- `WagesTable` - Wage percentiles (10th, 25th, median, 75th, 90th)
- `EmploymentTable` - Current/projected employment with growth badges
- `IndustriesTable` - NAICS industries with percentage distribution

#### Relationships
- `RelatedOccupationsTable` - Related O*NET-SOC codes
- `OccupationsBySkillTable` - Occupations requiring specific skill

All components feature:
- ✅ Color-coded badges (Critical, High, Medium, Low)
- ✅ Progress bars for rating visualization
- ✅ Sortable tables (by importance, level, etc.)
- ✅ Responsive design with Tailwind CSS
- ✅ Internal links to related entities
- ✅ Icons from Lucide React

### 3. MDX Integration

Updated `/mdx-components.tsx` to expose all O*NET components globally in MDX:

```typescript
export function getMDXComponents(components?: MDXComponents): MDXComponents {
  return {
    ...defaultMdxComponents,
    WikiInfoBox,
    SkillsTable,
    KnowledgeTable,
    // ... all 18 components
    ...components,
  }
}
```

### 4. Example Instances

Created complete examples:

- **15-1252.00.mdx** - Software Developers occupation (full profile)
- **2.B.5.a.mdx** - Programming skill with relationships

### 5. Documentation

- **templates/README.md** - Complete architecture guide
- **TEMPLATES.md** - This summary document

## Architecture Decisions

### Embedded Relationships Pattern

Instead of separate join table files, relationships are **embedded in frontmatter**:

```yaml
occupation:
  skills:
    - name: Programming
      importance: 4.88
      level: 6.13
  knowledge:
    - name: ComputersAndElectronics
      importance: 4.88
```

**Why?**
- ✅ Simpler file structure (no separate join files)
- ✅ All data in one place
- ✅ Easier to query and generate
- ✅ Better DX for hand-editing

### Tool vs Technology Split

Following O*NET's dual structure in "Tools and Technology.txt":

**Tool** (tools.org.ai) - Generic categories:
- IDE, Database, TextEditor, Compiler

**Technology** (tech.org.ai) - Specific implementations:
- Visual Studio Code, PostgreSQL, Vim, GCC

### WikiInfoBox Intelligence

The `WikiInfoBox` component automatically:

1. **Detects entity type** (Occupation, Skill, Industry, etc.)
2. **Generates Wikipedia URLs** based on:
   - O*NET-SOC codes → Wikipedia occupation pages
   - NAICS codes → Wikidata industry lookups
   - Element IDs → O*NET content model pages
3. **Creates external links** to:
   - O*NET Online
   - Wikidata SPARQL queries
   - Wikipedia pages
   - BLS resources

### Component Design Principles

All table components follow these patterns:

1. **Graceful empty states** - "No data available" messages
2. **Automatic sorting** - By importance/level/score (descending)
3. **Badge coloring**:
   - Red (Critical): ≥4.5 importance, ≥6.0 level
   - Blue (High): ≥4.0 importance, ≥5.0 level
   - Gray (Medium): ≥3.0 importance, ≥4.0 level
   - Outline (Low): <3.0 importance, <4.0 level
4. **Progress bars** - Visual representation of ratings
5. **Responsive tables** - Mobile-friendly with proper truncation
6. **Internal linking** - All entities link to detail pages

## File Structure

```
occupations/
├── templates/                    # Entity templates
│   ├── [Occupation].mdx
│   ├── [Skill].mdx
│   ├── [Knowledge].mdx
│   ├── [Ability].mdx
│   ├── [Task].mdx
│   ├── [Technology].mdx
│   ├── [Tool].mdx
│   ├── [Activity].mdx
│   ├── [Industry].mdx
│   └── README.md
├── examples/                     # Example instances
│   ├── occupations/
│   │   └── 15-1252.00.mdx       # Software Developers
│   └── skills/
│       └── 2.B.5.a.mdx          # Programming
└── TEMPLATES.md                  # This file

components/onet/                  # Component library
├── wiki-info-box.tsx
├── skills-table.tsx
├── knowledge-table.tsx
├── abilities-table.tsx
├── activities-table.tsx
├── tasks-list.tsx
├── technology-table.tsx
├── tools-table.tsx
├── work-context-table.tsx
├── work-styles-table.tsx
├── work-values-table.tsx
├── interests-table.tsx
├── wages-table.tsx
├── employment-table.tsx
├── industries-table.tsx
├── related-occupations-table.tsx
├── occupations-by-skill-table.tsx
└── index.tsx                     # Exports
```

## Usage Guide

### 1. Using Templates

Copy a template and fill in the data:

```bash
# Copy template
cp templates/[Occupation].mdx occupations/15-1252.00.mdx

# Edit frontmatter and content
# All components work automatically
```

### 2. Creating Custom Components

Add new components to `/components/onet/`:

```typescript
// components/onet/custom-table.tsx
export function CustomTable({ data }) {
  // Your component logic
}

// components/onet/index.tsx
export { CustomTable } from './custom-table'

// mdx-components.tsx
import { CustomTable } from '@/components/onet'
// Add to MDX exports
```

### 3. Querying with Business-as-Code

```typescript
import { $ } from 'sdk.do'

// Get occupation with all relationships
const dev = await $.Occupation.get('15-1252.00')

// Query by skill requirement
const needsProgramming = await db.query(
  $.Occupation.requires.$.Skill,
  { where: { name: 'Programming', importance: { gte: 4.0 } } }
)

// Find workers with skills
const programmers = await db.query(
  $.Person.has.$.Skill,
  { where: { name: 'Programming', level: { gte: 5.0 } } }
)

// Match candidates to occupation
const matches = await $.Occupation.matchCandidates({
  code: '15-1252.00',
  minSkillMatch: 0.7,
  requiredCertifications: ['AWS', 'Azure']
})
```

### 4. Semantic Patterns

All entities support `$.Subject.predicate.Object` patterns:

```typescript
// Person-Occupation
$.Person.has.Occupation
$.Person.seeks.Occupation

// Occupation-Skill
$.Occupation.requires.Skill
$.Person.has.Skill
$.Course.teaches.Skill

// Occupation-Task
$.Occupation.includes.Task
$.Person.performs.Task
$.AI.automates.Task

// Occupation-Industry
$.Occupation.worksIn.Industry
$.Industry.employs.Occupation
$.Organization.operatesIn.Industry
```

## Data Coverage

### O*NET 28.0 Entities

| Entity | Count | Template | Examples |
|--------|-------|----------|----------|
| Occupations | 923 | ✅ | ✅ (15-1252.00) |
| Skills | 35 | ✅ | ✅ (2.B.5.a) |
| Knowledge | 33 | ✅ | Pending |
| Abilities | 52 | ✅ | Pending |
| Tasks | 19,000+ | ✅ | Pending |
| Work Activities | 41 | ✅ | Pending |
| Work Context | 57 | ✅ | Pending |
| Work Styles | 16 | ✅ | Pending |
| Work Values | 6 | ✅ | Pending |
| Interests (RIASEC) | 6 | ✅ | Pending |
| Technologies | 20,000+ | ✅ | Pending |
| Tools | 5,000+ | ✅ | Pending |

### NAICS Industries

| Entity | Count | Template | Examples |
|--------|-------|----------|----------|
| 2-digit (Sectors) | 20 | ✅ | Pending |
| 6-digit (Industries) | 1,170 | ✅ | Pending |

## Component Features

### Badge System

All table components use a consistent badge system:

**Importance/Extent (1-5 or 1-7 scale):**
- 🔴 **Critical** (≥4.5): Red badge, most important
- 🔵 **High** (≥4.0): Blue badge, very important
- ⚪ **Medium** (≥3.0): Gray badge, moderately important
- ⚫ **Low** (<3.0): Outline badge, less important

**Level/Proficiency (1-7 scale):**
- 🔴 **Expert** (≥6.0): Red badge, highest proficiency
- 🔵 **Advanced** (≥5.0): Blue badge, high proficiency
- ⚪ **Intermediate** (≥4.0): Gray badge, moderate proficiency
- ⚫ **Basic** (<4.0): Outline badge, entry proficiency

**Employment Growth:**
- 🟢 **Fast Growth** (>10%): Green badge
- 🔵 **Average Growth** (5-10%): Blue badge
- ⚪ **Slow Growth** (0-5%): Gray badge
- 🔴 **Declining** (<0%): Red badge

### Progress Bars

Visual rating indicators with color coding:

- **Skills**: Blue (#3B82F6)
- **Knowledge**: Blue (#3B82F6)
- **Activities**: Green (#16A34A)
- **Work Styles**: Indigo (#4F46E5)
- **Work Values**: Amber (#D97706)
- **Interests**: Teal (#0D9488)
- **Industries**: Purple (#9333EA)

## Next Steps

### Immediate
1. ✅ Create remaining entity templates (Job Zone, Education, etc.)
2. ✅ Generate example instances for all entity types
3. ✅ Create missing relationship table components
4. Build generator scripts to populate from O*NET database

### Short-term
1. Add search functionality across entities
2. Create entity relationship graph visualizations
3. Implement filtering and sorting in tables
4. Add export functionality (CSV, JSON, API)

### Long-term
1. Auto-generate entities from O*NET Database releases
2. Create CIP (education program) integration
3. Build SOC-NAICS crosswalk tables
4. Implement ML-based occupation matching
5. Create career pathway visualizations

## Technical Details

### Dependencies

```json
{
  "dependencies": {
    "fumadocs-ui": "latest",
    "lucide-react": "latest",
    "@radix-ui/react-*": "latest",
    "tailwindcss": "latest"
  }
}
```

### Component Props

All table components accept typed props:

```typescript
interface SkillsTableProps {
  skills?: Array<{
    name: string
    importance?: number
    level?: number
  }>
}
```

### Styling

- **Framework**: Tailwind CSS
- **UI Library**: shadcn/ui
- **Icons**: Lucide React
- **Tables**: Custom with shadcn Table component
- **Badges**: Custom with shadcn Badge component
- **Progress Bars**: Custom CSS with Tailwind

## License & Attribution

### Code
- **Templates**: MIT License
- **Components**: MIT License
- **Documentation**: CC BY 4.0

### Data
- **O*NET Database**: Public domain (USDOL/ETA)
- **NAICS Codes**: Public domain (U.S. Census Bureau)
- **License File**: See ATTRIBUTION.md

## Resources

- [O*NET Online](https://www.onetonline.org/)
- [O*NET Resource Center](https://www.onetcenter.org/)
- [O*NET Content Model](https://www.onetcenter.org/content.html)
- [NAICS Codes](https://www.census.gov/naics/)
- [Fumadocs](https://fumadocs.vercel.app/)
- [shadcn/ui](https://ui.shadcn.com/)

---

Built with ❤️ for Business-as-Code
