# Thitiwat K.

## About me  
> Hi! I'm Beam, Y3 Computer Science student at National University of Singapore (NUS). I love cats, waffles and pancakes.

#### Interests
- High Performance Computing (HPC)
- CPU Micro-Optimization (prolly motivated by [CS4223](https://nusmods.com/courses/CS4223/multi-core-architectures))
- A bit of Programming Languages Development 
- Software Development (SWE)

---

## Work Experiences

**HPC Intern - National Supercomputing Centre Singapore (NSCC)**
<br><small> May 2026 - July 2026 | Fortran, CUDA, HPC
</small>

* Focuses on how to run quantum circuit simulation benchmarks effectively on large-scale NSCC systems. For instance, analysing performance characteristics and scability on various quantum circuits, and iteratively profiling & optimising system and environment configurations to acheive highest performance. 

* Adhoc tasks, such as setting up environment configurations, writing extra CUDA kernel codes,  packaging software, and writing documentation.


**Software Developer at Computing for
Voluntary Welfare Organisations (CVWO)** <br>
<small>May 2025 - July 2025 | SQL, Bash, Go, React Native, Redux </small><br>
Migrated the Home Personal Care (HPC) module from Ruby on Rails to Go, and developed SQL scripts to transfer data from the original infrastructure to the new system for data exports. Developing a mobile app to facilitate consent requests from Next of Kin for Kwong Wai Shiu Hospital (KWSH), integrated with the existing CVWO-AAC system.

**Software Developer at Source Academy** <br>
<small>Jan 2025 - May 2025 | TypeScript (ESTree) </small><br>
A one-semester project-based course (CP3108A) to improve Source Academy, a platform for NUS programming introductory courses (CS1101S). Please refer to [this section](#source-academy) for more details.

**Software Developer Intern at Lenor** <br>
<small>Sep 2024 - Dec 2024 | Express, Flask </small><br>
Developed and implemented an API management system for an essay grading platform. Trained generative adversarial network (GAN) model for strikethrough removal from student essays, improving the essay grading performance.

**Part-time Full-stack Developer at Association of Thai Students in Singapore (ATSIS)** <br>
<small>Sep 2024 - Jun 2025 | Next JS </small><br>
Developed and maintained the official website for Thai students in Singapore. Developed an E-Card component for the ATSIS student membership system, enabling digital membership verification
and streamlined access to exclusive benefits.

## Researches

**Research Student - Kamnoetvidya Science Academy**
<br><small> Jun 2022 - Oct 2023
</small></br>

* Investigated clustering behavior of magnetic dipoles in fluidic systems using LAMMPS molecular dynamics simulation framework
* Leveraged LAMMPS' multithreaded capabilities to optimize simulation performance and handle complex particle interactions


## Teaching Assistant

You can find my past teaching materials [here](teaching-materials/index.md).

**CS2105 Teaching Assistant** <br>
<small>AY 26/27 Sem 1</small><br>
Conduct two weekly tutorial sessions. Demo cool networking stuff (e.g. `wireshark`).

**CS2030s Teaching Assistant** <br>
<small>AY 25/26 Sem 2, AY 26/27 Sem 1</small><br>
Conduct weekly two-hour lab sessions and provide feedback for assignments.

**CS1101S Teaching Assistant** <br>
<small>AY 25/26 Sem 1</small><br>
Prepare studio materials and conduct weekly two-hour tutorial sessions for students. 
Teach some cool programming language related concepts such as substitution-based interpreter and metacircular evaluator.

## Open Source Contributions

### Source Academy
**Enhancing Stepper (Reduction-based Substitutor)** <br>
<small>Jan 2025 - May 2025 | [26th STePS](https://uvents.nus.edu.sg/event/26th-steps/module/CP3108/project/2), [js-slang PR](https://github.com/source-academy/js-slang/pull/1742) |  [Frontend PR](https://github.com/source-academy/frontend/pull/3125) </small>

- Collaborated on the reimplementation of JavaScript stepper, a step-by-step program execution visualization tool, adhering to [reduction logic](https://en.wikipedia.org/wiki/Lambda_calculus) to ensure correctness and enhance source code maintainability.<br>
- Creating a React custom code renderer from ESTree (inspired by [`react-ace`](https://www.npmjs.com/package/react-ace) and [`astring`](https://www.npmjs.com/package/astring) libraries) for the new stepper. You can try it out [here](https://sourceacademy.org/playground). Make sure that you select Source §1 or 2 and select the double arrow tab on the right to play with stepper.

> Remark: This JavaScript stepper is deprecated in AY26/27 Sem 1 since CS1101S has changed its curriculum from JavaScript to Python. However, the new version of stepper is originally based on our implementation.

---

## Personal Projects

**`pptx-probe` - Using PowerPoint as an IDE**<br>
<small> Go | [Github](https://github.com/CATISNOTSODIUM/pptx-probe) </small><br>
A simple automation tool that transforms Microsoft PowerPoint into a surprisingly capable IDE (I know it sounds stupid, but it's indeed stupid.) for technical presentations and rapid prototyping. It is designed to bridge the gap between static slides and active codebases by treating slide text boxes as source files.

 **BOF - An esoteric programming language (BF) with macros**<br>
<small>Typescript | [Github](https://bof-blush.vercel.app/) </small><br>
BOF is a BF interpreter with high level features such as variable declarations, assignments, macros and recursion. BOF uses recursive descent parsing with stack-based machine to interpret the program.

**`lenor-strikethrough-identifier` - A strikethrough identification server for essay grading**<br>
<small>Flask | [Github](https://github.com/CATISNOTSODIUM/lenor-strikethrough-identifier) </small><br>
A backend for identifying strikethrough images by using generative adversarial network (GAN) model. This is a part of my Lenor internship.

---
## Competitions

### Undergraduate

**9th APAC HPC-AI Competition (under Team Kent Ridge) | Meritous Award** 

- Playaround with `simpleFoam` (a CFD solver) and make it faster on national HPC clusters (ASPIRE 2A, Gadi).

> This is my first HPC competition. Despite being virtual-only, I have learned a lot about HPC-related concepts such as NUMA architectures, profiling (cough cough ... <del>claude</del> we write our own profiler), and funny ASPIRE 2A behaviors. I also met passionate teammates along the way. 

### Highschool

#### Olympiads
- **International Physics Olympiad (IPhO) | Silver Medal**<br>
<small> 2022 | Switzerland (Online) </small><br>
- **Asian Physics Olympiad (APhO) | Honourable Mention**<br>
<small> 2022 | India (Online) </small><br>
- **Thailand Physics Olympiad (TPhO) | Gold Medal**<br>
<small> TPhO 20 | Thailand </small><br>
- **Thailand Mathematics Olympiad (TMO) | Silver Medal**<br>
<small> TMO 17, 18 | Thailand </small><br>

> I did a fair bit of computational physics research in the past. However, looking back after taking parallel computing courses (check out [this](blogs/parallel.md)), I don't think what I've done is a good practice.

#### Mathematical Modeling
Mathematical modeling competition is a team competition that encourages students to come up with mathematical models to solve real-world problems under limited days (5 days for IMMC, 2 weeks for HiMCM). This is definitely one of my favourite types of competition. Props to all of my teammates for carrying the team!

- **The 2022 International Mathematical Modeling Challenge (IMMC) - Outstanding Award**<br>
<small> Task: Aboard! Boarding and Disembarking a Plane | [Our Solution](https://www.immchallenge.org/Contests/2022/papers/2022031.pdf) </small><br>
A finite automata model for evaluating the efficiency of various boarding and disembarking strategies 

- **The 2024 International Mathematical Modeling Challenge (IMMC) - Finalist Award**<br>
<small> Task: Picking the Perfect Pet </small><br>
A decision model (FAHP) for selecting the ideal pet based on factors such as household income and geographic location.

- **The 2023 High School Mathematical Contest in Modeling (HiMCM) - Finalist Award**<br>
<small> Task: Dandelions </small><br>
Developed a finite automata model to predict and analyze the ecological and economic impacts of dandelion (Taraxacum officinale) proliferation.
