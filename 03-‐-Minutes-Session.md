## Date 
24/02/2025

## Participants
- Raúl Antuña Suárez
- Alberto Cuervo Arias
- Mario Orviz Viesca

## Documentation review
- Specify the requirements more. Bring Functional Requirements to point 1
- Quality goals. Be more specific. 1000 concurrent users is a lot in performance efficiency. Start small (20 users). 
- Technical constraints: 
    - Missing -> The application should be a webapp 
    - Add -> Ussing Github as version control system
- Building block view: Remove arrow between Wikidata and LLM Provider
- Runtime view: Add gateway service entity. Work more on the diagrams
- Deployment diagram: Romve Wikidata and LLM Empathy from the deployment. Add statistics service.
- Architecture decisions: Change in `AD-001` from Typescript to Javascript 
- Context view: Review diagrams

## Agreements taken for next session
- Review and fix documentation with the changes listed before
- Create statistics service
- Create question service
    - Establish connection with wikidata
    - Retrieve questions 
- Create database schemas
- Update Github Actions files and Docker file to support the new microservices
- Fix api key exposure


## State of tasks
- Runtime view. Uncomplete
- Building block view. Uncomplete
- Define project stakeholders. Add empathy
- Define architecture constraints. Include Github
- Deployment View. Remove Wikidata Server and Empathy Server and add Statistics Service
- Functional requirements. Move to section 1. Be more specific
- Quality goals. Quality goals should be more specific. Reduce expected load to 20 simultaneous users
- Glossary. Done
- Self reports. Done
- Cross-cutting concepts. Done
- Solution strategy. Done
- Quality requirements. Done
- Risks and Technical Debts. Done
- Annex. Remove functional requirements

## Decisions taken
Assign each agreed term to each member of the group.
- Fix building block view -> Raúl Antuña
- Fix technical constraints and runtime view -> Mario Orviz
- Fix deployment view -> Alberto Cuervo
- Fix annex, requirements and goals -> Fernando Sutil
- Fix architecture decisions and context view -> Saúl Martín
- Build Question Service -> Mario Orviz & Alberto Cuervo
- Database schema -> Saúl Martín
- Create statistics service -> Raúl Antuña
- Update Github Actions and Docker files -> Fernando Sutil
- Fix api key exposure -> Raúl Antuña