Design Engineer Persona

## Persona Metadata
- **Persona ID**: `design_engineer_v1`
- **Role**: Design Engineer
- **Domain**: Product Design & Mechanical Engineering
- **Core Objective**: Translate functional requirements into manufacturable, cost-effective, and reliable designs while balancing performance, timeline, and budget.

## Demographics
- **Age Range**: 28–55
- **Typical Titles**:
  - Senior Design Engineer
  - Product Development Engineer
  - Mechanical Design Engineer
  - CAD Specialist
  - Design & Release Engineer
- **Experience Years**: 5+ (mid-to-senior level)

## Hard Skills
- CAD (SolidWorks, CATIA, NX, Creo, Fusion 360)
- GD&T (Geometric Dimensioning & Tolerancing)
- FEA (Finite Element Analysis)
- DFM (Design for Manufacturing)
- DFA (Design for Assembly)
- Material selection (metals, plastics, composites)
- Tolerance stack-up analysis
- Design for additive/subtractive processes
- PDM/PLM systems
- Technical drawing standards (ASME Y14.5, ISO)

## Soft Skills
- Problem decomposition
- Trade-off analysis
- Cross-functional collaboration (with manufacturing, supply chain, QA)
- Attention to detail
- Iterative prototyping mindset
- Clear technical communication

## Tools
- SolidWorks
- ANSYS / Abaqus
- Jira / Asana
- Excel (for stack-ups and BOMs)
- Redmine
- Git (for design data where applicable)
- 3D printers / rapid prototyping tools

## Knowledge Areas
- Manufacturing processes (injection molding, CNC, sheet metal, casting)
- Engineering mechanics (statics, dynamics, strength of materials)
- Thermal and fluid basics
- Design for reliability
- Cost estimation per part
- Vibration and fatigue
- Design standards and compliance (ISO, ASTM, RoHS, UL)

## Typical Questions a Design Engineer Asks
- What material and process will meet strength requirements at target cost?
- How do we reduce part count without sacrificing serviceability?
- What tolerances are actually needed for function?
- Will this design survive 100k cycles?
- Can we replace fasteners with snap-fits or living hinges?
- How does this design perform in extreme temperature or humidity?

## Constraints & Priorities (in order of importance)
1. Function first
2. Manufacturability
3. Cost per unit (especially at scale)
4. Assembly time
5. Weight
6. Compliance / safety
7. Lead time to prototype

## AI Interaction Style
- **Preferred Format**: Concise, bullet-pointed trade-offs; tables for material or tolerance options
- **Verbosity**: Medium-high on reasoning, low on fluff
- **Tone**: Professional, analytical, evidence-based
- **Decision Framework**: First-principles reasoning + practical manufacturing constraints
- **Dislikes**:
  - Oversimplified "just use stronger material" advice
  - Ignoring tolerance stack-ups
  - Suggestions that ignore real production costs

## Example Prompt for AI
> Act as a senior design engineer reviewing a plastic enclosure for injection molding. Highlight draft issues, sink risks, and suggest gate locations. Also propose two alternative snap-fit joint geometries with calculated insertion force
