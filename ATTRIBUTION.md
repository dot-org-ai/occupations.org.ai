# Attribution

This document provides detailed attribution for all data sources used in occupations.org.ai.

## Data Sources

### O*NET (Occupational Information Network) 28.0

- **Source**: [O*NET OnLine](https://www.onetonline.org)
- **License**: Public Domain (U.S. Government Work)
- **Copyright**: U.S. Department of Labor/Employment and Training Administration
- **Data Used**: 923 occupations with skills, abilities, knowledge domains, work activities, and tasks
- **Attribution Required**: Yes (courtesy)
- **Changes Made**: Semantic structuring, MDX generation, Business-as-Code integration

**Citation**:
```
O*NET 28.0 Database
U.S. Department of Labor, Employment and Training Administration
https://www.onetonline.org
Public Domain
```

## How We Use This Data

The occupations.org.ai ontology extends O*NET data by:

1. **Structured Ontology**: Converting occupation data into semantic MDX files with frontmatter
2. **Skills & Competencies**: Mapping 71 skills, 57 abilities, and 39 knowledge domains
3. **Work Activities**: Organizing detailed work context and task information
4. **Business-as-Code Integration**: Enabling semantic patterns for `$.Occupation.requires.Skill` usage
5. **Agent Capabilities**: Defining autonomous agent roles based on occupational requirements
6. **SDK Integration**: Seamless integration with sdk.do and the .org.ai ecosystem

## Our License

This derived work is licensed under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). While the original O*NET data is in the Public Domain, we apply CC BY-SA 4.0 to our derived work to ensure attribution and that improvements remain open.

## Required Attribution

When using occupations.org.ai, please include:

```
Based on occupations.org.ai (https://occupations.org.ai)
Data sourced from O*NET 28.0 (https://www.onetonline.org)
U.S. Department of Labor, Employment and Training Administration
Licensed under CC BY-SA 4.0
```

## Acknowledgments

We are grateful to the U.S. Department of Labor's Employment and Training Administration for developing and maintaining O*NET, the nation's primary source of occupational information. O*NET provides comprehensive data on hundreds of occupations, helping millions of job seekers, students, businesses, and workforce professionals make informed decisions.

O*NET has been continuously updated since 1998, representing decades of research and collaboration with industry experts, workers, and occupational analysts.

## Disclaimer

The O*NET database is made available by the U.S. Department of Labor and is in the Public Domain. The information provided is for educational and informational purposes. The .do Platform Team makes no warranty regarding the accuracy or completeness of the data.

## Contact

For questions about attribution or licensing:
- Website: https://occupations.org.ai
- GitHub: https://github.com/dot-org-ai/occupations.org.ai/issues
- Community: https://github.com/dot-org-ai/community

## Updates

This attribution document is maintained alongside the occupations.org.ai repository. Last updated: 2025-01-17
