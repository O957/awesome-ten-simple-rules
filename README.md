# Awesome Ten Simple Rules [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

A curated[^curation_details] list of awesome resources on the "Ten Simple Rules" article series[^definition_ten_simple_rules].

![](./assets/tsr.jpg) [^image_attribution]

[^definition_ten_simple_rules]: The **Ten Simple Rules** series is a long-running collection of editorial articles published primarily in [PLOS Computational Biology](https://journals.plos.org/ploscompbiol/), in which experienced researchers distill practical guidance for scientific careers, computational research, software, data stewardship, writing, training, and community-building into concise lists of ten rules each. Launched by founding editor-in-chief [Philip E. Bourne](https://en.wikipedia.org/wiki/Philip_Bourne) in 2005 with "Ten Simple Rules for Getting Published," the series has grown to span hundreds of contributions and is indexed in the PLOS Collection. The format is widely imitated across other journals as a vehicle for community-sourced best-practice guidance. CITATION: PLOS Computational Biology. "Ten Simple Rules Collection." PLOS, accessed April 27, 2026..

[^curation_details]: This list follows specific scoping guidelines. **Collections & Indexes** points to canonical lists of the series. **Foundational Articles & Frameworks** lists complementary non-rules papers (Best Practices, Good Enough Practices, Barely Sufficient Practices) commonly cited alongside the series as conceptual anchors. **Computational Research & Reproducibility** covers rules papers on planning, recording, and sharing computational work. **Scientific Software & Code** covers rules on writing, reviewing, and sustaining research software. **Data Stewardship & Sharing** covers rules on managing, citing, and reusing scientific data. **Writing, Publishing & Communication** covers rules on papers, figures, referencing, and reviewing. **HPC & Infrastructure** covers rules on clusters, benchmarking, and sustainable infrastructure. **Training, Mentoring & Careers** covers rules on teaching, mentoring, and career navigation. **AI & Emerging Practice** covers recent rules papers on AI-assisted scientific work. **Meta** covers rules-about-rules and reflections on the series itself.

[^image_attribution]: Image: [Clock tower of the Catedral Católica de Loja, Ecuador](https://commons.wikimedia.org/wiki/File:Clock_tower_of_the_Catedral_Cat%C3%B3lica_de_Loja,_Ecuador.jpg) by Martín Vasco, via Wikimedia Commons, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Cropped to a banner from the original. Image Description: a cathedral clock tower showing ten o'clock.

## Contents

- [Foundations](#foundations)
- [Collections & Indexes](#collections--indexes)
- [Computational Research & Reproducibility](#computational-research--reproducibility)
- [Scientific Software & Code](#scientific-software--code)
- [Data Stewardship & Sharing](#data-stewardship--sharing)
- [Writing, Publishing & Communication](#writing-publishing--communication)
- [HPC & Infrastructure](#hpc--infrastructure)
- [Training, Mentoring & Careers](#training-mentoring--careers)
- [AI & Emerging Practice](#ai--emerging-practice)
- [Meta](#meta)
- [People](#people)
- [Related Awesome Lists](#related-awesome-lists)
- [Code of Conduct](#code-of-conduct)

## Foundations

- [Best Practices for Scientific Computing](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1001745)[^ten_simple_rules-best-practices-for-scientific-computing] - Wilson et al. (2014, PLOS Biology): "Write programs for people, not computers," version control, modular design, automated tests, and similar recommendations that map directly onto a checklist.
- [Good Enough Practices in Scientific Computing](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510) - (Wilson et al., 2017): Pragmatic minimum-viable practices for data management, project organization, and collaboration.
- [Barely Sufficient Practices in Scientific Computing](https://www.cell.com/patterns/fulltext/S2666-3899(20)30246-X) - (Lee & Bacon, 2021, Patterns): "Barely sufficient" philosophy applying FAIR ideas to research software.
- [Best Practices for Computational Science: Software Infrastructure and Environments for Reproducible and Extensible Research](http://openresearchsoftware.metajnl.com/articles/10.5334/jors.ay/) - (Stodden & Miguez, 2014, JORS): Reproducibility, sharing, and extensibility practices for computational research.
- [BSSw.io](https://bssw.io) - Curated community hub for scientific-software best-practice articles, especially in HPC.
- [Software Carpentry](https://software-carpentry.org) - Training programme that operationalizes many "rules" recommendations into hands-on lessons.

## Collections & Indexes

- [PLOS Ten Simple Rules Collection](https://collections.plos.org/collection/ten-simple-rules/)[^ten_simple_rules-plos-ten-simple-rules-collection] - Canonical, regularly updated index of every "Ten Simple Rules" article published by PLOS.
- [SFU Biology BISC 830 Compilation](https://www.sfu.ca/biology/courses/bisc830/TenSimpleRulesCollection.pdf) - Course-curated PDF compilation of foundational rules papers organized by topic.
- [r/bioinformatics: Ten Simple Rules thread](https://www.reddit.com/r/bioinformatics/comments/12puflj/plos_computational_biology_ten_simple_rules_papers/) - Community thread highlighting which rules papers practitioners find most useful.

## Computational Research & Reproducibility

- [Ten Simple Rules for Reproducible Computational Research](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003285)[^ten_simple_rules-ten-simple-rules-for-reproducible-computational-research] - Sandve et al. (2013): Avoid manual data manipulation, record intermediate results, archive raw data behind plots, and share scripts and results.
- [Ten Simple Rules for Effective Computational Research](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003506) - (Osborne et al., 2014): Practical habits for planning, automation, version control, testing, and documentation in computational projects.
- [Ten Simple Rules for Quick and Dirty Scientific Programming](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008549) - (Balaban et al., 2021): When and how to cut corners responsibly during exploratory or prototype work, and how to transition to robust workflows at publication time.
- [Ten Simple Rules for Reproducible Research in Jupyter Notebooks](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007007) - (Rule et al., 2019): Notebook-specific guidance on telling a story with code, using version control, and keeping notebooks runnable end-to-end.
- [Ten Simple Rules for Documenting Scientific Software](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006561) - (Lee, 2018): What to document, for whom, and at which level of detail to make computational research transparent.

## Scientific Software & Code

- [Ten Simple Rules for the Open Development of Scientific Software](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002802)[^ten_simple_rules-ten-simple-rules-for-the-open-development-of-scientific-software] - Prlić & Procter (2012): Licensing, community building, transparent development, contribution management, and long-term maintenance of open scientific code.
- [Ten Simple Rules on Writing Clean and Reliable Open-Source Scientific Software](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1009481) - (Hunter-Zinck et al., 2021): Coding style, modularity, defensive programming, unit tests, coverage, and continuous integration for scientific code.
- [Ten Simple Rules for Scientific Code Review](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012375) - (Tan et al., 2024): How to conduct and integrate code review in research; checklist for clarity, modularity, tests, and documentation.
- [Ten Simple Rules for Taking Advantage of Git and GitHub](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004947) - (Perez-Riverol et al., 2016): Practical guidance for using version control in research projects.
- [Ten Simple Rules for Making Research Software More Robust](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005412) - (Taschuk & Wilson, 2017): Defensive coding, error handling, and packaging practices that reduce bit-rot in research code.
- [Ten Simple Rules for Writing a Paper About Scientific Software](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008390) - (Marwick, 2020): How to structure a software paper, including reproducibility statements and tutorials.

## Data Stewardship & Sharing

- [Ten Simple Rules for the Care and Feeding of Scientific Data](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003542)[^ten_simple_rules-ten-simple-rules-for-the-care-and-feeding-of-scientific-data] - Goodman et al. (2014): Data documentation, formats, identifiers, and lifecycle care.
- [Ten Simple Rules to Make Computable Knowledge Shareable and Reusable](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012179) - (Flynn et al., 2024): Packaging models, knowledge artifacts, and decision logic for reuse.
- [Ten Simple Rules for Creating a Good Data Management Plan](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004525) - (Michener, 2015): Concrete advice for writing DMPs that funders and collaborators can use.
- [Ten Simple Rules for Digital Data Storage](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005097) - (Hart et al., 2016): File-format, backup, and integrity practices for long-lived datasets.
- [Ten Simple Rules for Effective Research Data Management](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013779) - (Hassenstein & Jung, 2025): Planning, organizing, documenting, and preserving research data across the project lifecycle.
- [Ten Simple Rules for Good Model-Sharing Practices](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012702) - (Kherroubi Garcia et al., 2025): Packaging and documenting computational models so others can find, run, and reuse them.

## Writing, Publishing & Communication

- [Ten Simple Rules for Structuring Papers](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619)[^ten_simple_rules-ten-simple-rules-for-structuring-papers] - Mensh & Kording (2017): Hierarchical structuring principles to make papers easier to read and review.
- [Ten Simple Rules for Responsible Referencing](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006036) - (Penders, 2018): Norms for citation practice and avoiding citation pathologies.
- [Ten Simple Rules for Better Figures](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003833) - (Rougier et al., 2014): Figure design choices that aid comprehension and reproducibility.
- [Ten Simple Rules for Writing a Literature Review](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003149) - (Pautasso, 2013): Scoping, reading, synthesis, and writing strategies for review articles.
- [Ten Simple Rules for Writing a PLOS Ten Simple Rules Article](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003858)[^ten_simple_rules-ten-simple-rules-for-writing-a-plos-ten-simple-rules-article] - Dashnow, Lonsdale & Bourne (2014): Self-referential meta-rules for authoring in the series.

## HPC & Infrastructure

- [Ten Simple Rules for Success with HPC, i.e. Responsibly BASHing that Linux Cluster](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1009207) - (Wakefield et al., 2021): Responsible and effective use of shared HPC environments.
- [Ten Simple Rules for Building and Maintaining Sustainable HPC Infrastructure for Research in Resource-Limited Settings](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013481) - (2025): Sustainability, documentation, training, and automation for research computing infrastructure.
- [Best Practices for Scientific Benchmarking of Parallel Computing Systems (Hoefler & Belli)](https://htor.inf.ethz.ch/publications/img/hoefler-scientific-benchmarking.pdf) - Twelve recommendations for reporting parallel-computing performance results, often cited alongside the rules series.

## Training, Mentoring & Careers

- [Ten Simple Rules for Training Scientists to Make Better Software](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012410) - (2024): Curriculum, practice, tooling, and culture changes to improve scientific software skills.
- [Ten Simple Rules to Achieve a PhD](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006540) - (Vasilevsky et al., 2018): Survival and success guidance for doctoral students.
- [Ten Simple Rules for Selecting a Postdoctoral Position](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002521) - (Bourne & Friedberg, 2006): Foundational career-stage advice from the series' early years.
- [Ten Simple Rules for Choosing Between Industry and Academia](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004085) - (Searls, 2014): Decision framework for early-career scientists.
- [Ten Simple Rules for Lifelong Learning, According to Hamming](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006269) - (Erren et al., 2018): Career-long learning habits drawn from Richard Hamming's lectures.
- [Ten Simple Rules for Successfully Carrying Out Funded Research Projects](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012431) - (Forero et al., 2024): Project-management habits for delivering on grant commitments.
- [Ten Simple Rules for Early-Career Researchers Supervising Short-Term Student Projects](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013690) - (Crossley & Maini, 2025): Scoping, mentoring, and managing brief student research placements.
- [Ten Simple Rules for Recognizing Data and Software Contributions in Hiring, Promotion, and Tenure](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1012296) - (Puebla et al., 2024): Crediting non-traditional research outputs in academic evaluation.
- [Ten Simple Rules for Protecting Research Integrity](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004388) - (Kretser et al., 2015): Conduct standards for trustworthy, reproducible research.
- [Ten Simple Rules for Hosting Artists in Scientific Labs](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008675) - (Ouellet et al., 2021): Cross-disciplinary collaboration patterns for sci-art residencies and lab culture.

## AI & Emerging Practice

- [Ten Simple Rules for Using Large Language Models in Science, Version 1.0](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011767)[^ten_simple_rules-ten-simple-rules-for-using-large-language-models-in-science-version-1-0] - Smith et al. (2024): Safeguards across five areas of concern, plus the areas where LLMs can genuinely support research if used carefully.
- [Ten Simple Rules for Navigating AI in Science](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013259) - (Crilly et al., 2025): Rules ordered along the scientific workflow, from framing the problem and choosing algorithms to coding and ethics.
- [Ten Simple Rules for Optimal and Careful Use of Generative AI in Science](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013588) - (Helmy et al., 2025): Guidance for using generative AI tools responsibly across the research lifecycle.
- [Ten Simple Rules to Leverage Large Language Models for Getting Grants](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011863) - (Seckel et al., 2024): Using LLMs to support grant writing while preserving rigor and authorship integrity.
- [Ten Simple Rules for AI-Assisted Coding in Science (preprint)](https://arxiv.org/abs/2510.22254) - Validation, testing, and human-oversight practices for using LLM-based coding assistants in research workflows.

## Meta

- [Scientist Sees Squirrel: 10 Simple Rules for Writing 10 Simple Rules Papers (blog)](https://scientistseessquirrel.wordpress.com/2023/10/31/10-simple-rules-for-writing-10-simple-rules-papers/) - Lighter, opinionated take on the genre's conventions and pitfalls.
- [Mark Rowe: Summary of "Ten Simple Rules for Structuring Papers"](https://www.mrowe.co.za/blog/2019/03/summary-ten-simple-rules-for-structuring-papers/) - Worked summary of one of the most-cited rules papers, useful as a teaching aid.

## People

- [Philip E. Bourne](https://github.com/bouralab) - University of Virginia / former founding editor-in-chief, PLOS Computational Biology. Originated the "Ten Simple Rules" series and authored or co-authored many entries.
- [Greg Wilson](https://github.com/gvwilson) - Founder of Software Carpentry. Lead author of "Best Practices for Scientific Computing" and "Good Enough Practices in Scientific Computing," widely cited alongside the rules series.
- [Geir Kjetil Sandve](https://github.com/sandve) - University of Oslo. First author of "Ten Simple Rules for Reproducible Computational Research."
- [Andreas Prlić](https://github.com/andreasprlic) - Co-author of "Ten Simple Rules for the Open Development of Scientific Software."
- [Morgan Taschuk](https://github.com/mtaschuk) - Ontario Institute for Cancer Research. Co-author of "Ten Simple Rules for Making Research Software More Robust."
- [Konrad Kording](https://github.com/KordingLab) - University of Pennsylvania. Co-author of "Ten Simple Rules for Structuring Papers."
- [Nicolas P. Rougier](https://github.com/rougier) - INRIA. Lead author of "Ten Simple Rules for Better Figures."

## Related Awesome Lists

- [Awesome Reproducible Research](https://github.com/leipzig/awesome-reproducible-research) - Tools and references for reproducible computational research.
- [Awesome Open Science Software](https://github.com/ASSERT-KTH/awesome-open-science-software) - Open-science resources for software and computational science.
- [Awesome Research Software Engineering](https://github.com/hifis-net/awesome-rse) - Research software engineering resources.
- [Awesome Scientific Writing](https://github.com/writing-resources/awesome-scientific-writing) - Tools and guides for scientific writing.
- [Awesome Scientific Computing](https://github.com/nschloe/awesome-scientific-computing) - Useful resources for scientific computing and numerical analysis.
- [Awesome Bioinformatics](https://github.com/danielecook/Awesome-Bioinformatics) - Bioinformatics libraries and software.
- [Awesome Research](https://github.com/emptymalei/awesome-research) - Tools to help with research workflows, writing, and reference management.
- [Awesome PhD](https://github.com/helenahartmann/awesome-PhD) - Academia-focused resources for doctoral students and early-career researchers.
- [Awesome PhD Advice](https://github.com/pliang279/awesome-phd-advice) - Collected advice for prospective and current PhD students.
- [Awesome Code Review](https://github.com/joho/awesome-code-review) - Articles, papers, and tools on code review practice.
- [Awesome Research Software Registries](https://github.com/NLeSC/awesome-research-software-registries) - Registries for publishing and discovering research software.

## Contributing

Notice anything missing that would be a good fit? If interested in contributing, please see the [contributing file](./CONTRIBUTING.md) for further direction.

If you find this list useful, please consider starring the repository.

## Code of Conduct

Please see the [code of conduct](./CODE_OF_CONDUCT.md).

[^ten_simple_rules-plos-ten-simple-rules-collection]: The authoritative home of the series, maintained by PLOS Computational Biology. See the founding editorial by Philip E. Bourne, "Ten Simple Rules for Getting Published" ([doi.org/10.1371/journal.pcbi.0010057](https://doi.org/10.1371/journal.pcbi.0010057), 2005).

[^ten_simple_rules-best-practices-for-scientific-computing]: The most-cited companion to the rules series; doi: [doi.org/10.1371/journal.pbio.1001745](https://doi.org/10.1371/journal.pbio.1001745). Lead author [Greg Wilson](https://third-bit.com/about/) founded Software Carpentry.

[^ten_simple_rules-ten-simple-rules-for-reproducible-computational-research]: One of the most-cited entries in the series; doi: [doi.org/10.1371/journal.pcbi.1003285](https://doi.org/10.1371/journal.pcbi.1003285). First author [Geir Kjetil Sandve](https://www.mn.uio.no/ifi/english/people/aca/geirksa/) (University of Oslo).

[^ten_simple_rules-ten-simple-rules-for-the-open-development-of-scientific-software]: doi: [doi.org/10.1371/journal.pcbi.1002802](https://doi.org/10.1371/journal.pcbi.1002802). Co-author Andreas Prlić is a longtime open-source structural-bioinformatics developer.

[^ten_simple_rules-ten-simple-rules-for-the-care-and-feeding-of-scientific-data]: doi: [doi.org/10.1371/journal.pcbi.1003542](https://doi.org/10.1371/journal.pcbi.1003542). A frequently cited anchor for [research data management](https://en.wikipedia.org/wiki/Research_data_archiving) practice.

[^ten_simple_rules-ten-simple-rules-for-structuring-papers]: doi: [doi.org/10.1371/journal.pcbi.1005619](https://doi.org/10.1371/journal.pcbi.1005619). Co-author [Konrad Kording](https://kordinglab.com) (University of Pennsylvania) is a prominent computational neuroscientist.

[^ten_simple_rules-ten-simple-rules-for-using-large-language-models-in-science-version-1-0]: doi: [doi.org/10.1371/journal.pcbi.1011767](https://doi.org/10.1371/journal.pcbi.1011767). An early consensus guide to using [large language models](https://en.wikipedia.org/wiki/Large_language_model) in research.

[^ten_simple_rules-ten-simple-rules-for-writing-a-plos-ten-simple-rules-article]: doi: [doi.org/10.1371/journal.pcbi.1003858](https://doi.org/10.1371/journal.pcbi.1003858). Co-authored by series founder Philip E. Bourne.
