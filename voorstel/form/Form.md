# BAP voorstel:

## Probleembeschrijving:
*because my copromotor is based in England, I’ll write my thesis in English.
Kiln is a documentation (note: can you use it for something else) site generator in Swift, built by Broken Hands. It’s the modern alternative for DocC, with type)-safe configuration in Swift and a build without YAML(note: yaml is no toolchain) or Python toolchain.
But it has its shortcomings: Kiln doesn’t support syntax highlighting, diagrams and mathematical notations in LaTeX. Although these all are essential for technical documentation. The most obvious solution for these deficiencies is to integrate libraries like Highlight.js, Mermaid and MathJax. But those all collide with the core concept of Kiln: building without Yaml or external toolchain. It’s actually the exact opposite: in the browser these libraries weigh down the pages, the content doesn’t render without JavaScript and the build process also requires an external toolchain like Node.JS or Bun. Determining which rendering strategy is the best for a Swift-based generator hasn’t been investigated (yet).


## Bronnen die de nood staven
Aghajani, E., Nagy, C., Vega-Márquez, O. L., Linares-Vásquez, M., Moreno, L., Bavota, G. & Lanza, M. (2019). Software documentation issues unveiled. In Proceedings of the 41st International Conference on Software Engineering (pp. 1199–1210). IEEE.
https://ieeexplore.ieee.org/document/8811931


Aghajani, E., Nagy, C., Linares-Vásquez, M., Moreno, L., Bavota, G., Lanza, M. & Shepherd, D. C. (2020). Software documentation: The practitioners’ perspective. In Proceedings of the 42nd International Conference on Software Engineering (pp. 590–601). ACM.
https://dl.acm.org/doi/10.1145/3377811.3380405


Broken Hands. (2026). Kiln: A documentation-site generator written in Swift.
https://kiln.brokenhands.io/

Woodward, M. & Biagianti, A. (2022, 14 februari). Include diagrams in your Markdown files with Mermaid. The GitHub Blog. https://github.blog/2022-02-14-include-diagrams-markdown-files-mermaid/
Woodward, M. & Herzka, T. (2022, 19 mei). Math support in Markdown. The GitHub Blog. https://github.blog/2022-05-19-math-support-in-markdown/

*There is no direct publication which states that Kiln specifically needs these features. Which makes sense because Kiln 1.0 was only released in June 2026. These features are however highly requested in other similar frameworks.


## Onderzoeksvraag:
Which rendering strategy for syntax highlighting, Mermaid-diagrams and mathematical notations offers the best balance between loadtimes, pageweight, buildtime and accessibility in the Swift-documentation generator Kiln  without requiring an external toolchain? (Syntax highlighting based on the Swift compiler is out of scope, as agreed with Mr Van Impe.) (note: how can kiln be a replacement for for example vitepress or another existing framework) (kiln has it’s advantages: we have two courses we want to digitize, can we use Kiln for the entire use case? ← is an example of a concrete use case)












### Deelonderzoeksvragen probleemdomein:
Which types of technical content (codefragments, diagrams and formulas) appear in the documentation of Swift projects.?

How do similar generators like DocC, Jekyll and Material for MkDocs support these contents and which rendering strategy do they use?

What limitations does the architecture of Kiln (Markdown-processing, leaf-templates, Swift-only build and supporting platforms) impose upon the addition of these functions?

What functional and non-functional requirements must the solution meet according to broken hands?

### Deelonderzoeksvragen oplossingen domein:

Which rendering strategies are feasible within Kiln: loading in the browser, rendering during the build using an embedded JavaScript-engine or native Swift-alternatives?

How can an expansion mechanism be designed in such a way that functions become optional and configurable using the type-safe Swift configuration of Kiln?

How do the implemented strategies score on loadtime, pageweight, buildtime and accessibility on an established reference site?


### Bronnen probleemdomein:

Aghajani, E., Nagy, C., Linares-Vásquez, M., Moreno, L., Bavota, G., Lanza, M. & Shepherd, D. C. (2020). Software documentation: The practitioners’ perspective. In Proceedings of the 42nd International Conference on Software Engineering (pp. 590–601). ACM. https://dl.acm.org/doi/10.1145/3377811.3380405

Cadavid, H., Andrikopoulos, V. & Avgeriou, P. (2022). Documentation-as-code for interface control document management in systems of systems: A technical action research study. In Software Architecture (ECSA 2022), Lecture Notes in Computer Science (pp. 19–37). Springer. https://link.springer.com/chapter/10.1007/978-3-031-16697-6_2

Jongeling, R., Cicchetti, A. & Ciccozzi, F. (2025). How are informal diagrams used in software engineering? An exploratory study of open-source and industrial practices. Software and Systems Modeling, 24(3), 601–613. https://link.springer.com/article/10.1007/s10270-024-01252-3

### Bronnen oplossingendomein:
Vepsäläinen, J., Hellas, A. & Vuorimaa, P. (2023). Implications of edge computing for static site generation. In Proceedings of the 19th International Conference on Web Information Systems and Technologies (pp. 223–231). SciTePress. https://www.scitepress.org/Link.aspx?doi=10.5220/0012173900003584

Palma, M. E., Salza, P. & Gall, H. C. (2022). On-the-fly syntax highlighting using neural networks. In Proceedings of the 30th ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering (ESEC/FSE). ACM. https://dl.acm.org/doi/10.1145/3540250.3549109

Wehner, N., Seufert, M., Schatz, R. & Hoßfeld, T. (2023). Do you agree? Contrasting Google’s Core Web Vitals and the impact of cookie consent banners with actual web QoE. Quality and User Experience, 8, 5. https://link.springer.com/article/10.1007/s41233-023-00058-3

Cervone, D. & Sorge, V. (2020). MathJax: The present and the future. Notices of the American Mathematical Society, 67(10), 1623–1625. https://www.ams.org/journals/notices/202010/rnoti-p1623.pdf













## More notes:
Docc begonnen als documentatie tool
→ moest meer kunnen dan documentatie
→ documentation compiler
→ Tooling voor andere platformen is niet wat het moet zijn
→ Windows bijna niet ondersteund
→

Swift UI tutorials


Kiln heeft:
Dynamische Light dark toggle
Zoeken


geen shortcomings
Heeft Kiln alle features omdat het een nieuw framework is
Geen bestaande cursussen in vitepress porten naar Kiln
→ welke features ontbreken er
→ wat zijn de workarounds
→ POC met porten van één stuk cursus die alle features bevat

Highlight.js, Mermaid and MathJax
Kunnen we de site zo static mogelijk maken
dus al die libraries vervangen door server side alternatieven
custom swift klasses die configureerbaar zijn


Doel: besetaande framework met kiln vergelijken op basis van een minimale project met alle vereisten vergelijken


Jekyll
elementryUI
Actor RPC
GRPC
Elementery UI






Vereisten oplijsten
Vereisten aftoetsen
Tekorten implementatie voorzien (technisch luik)
Porten zelf laten werken → een volwaardige alternatief voorzien

→ volgende stap: zo static mogelijk principe behouden
→ highlight js, mermaid, mathjax in de build laten gebeuren
→ willen geen javascript frameworks meegeven naar de client (liefst zo plain mogelijk)
→ kan Kiln ook gebruikt worde nvoor andere soorten websites
→ dus ook iets van templates voorzien (componenten) om paginas op te bouwen, dus kan het Jekyll vervangen
→ templating


