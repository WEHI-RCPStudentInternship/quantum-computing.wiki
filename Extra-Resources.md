## Definition List

**Qubit**
Subatomic particles that move rapidly between states.
Example: electrons that change between spin states.
 
**Superposition**
Analogy: When a coin is being flipped, it is in a state of superposition between its two faces; heads and tails. Similarly, qubits in their natural states exist a superposition of both their up and down (0 or 1) states. However, when the coin is stopped, or the qubit is measured, it can only exist in a definitive pure state.

**Entanglement**
When 2 or more qubits are in a closed state of superposition. Their final outcomes when measured, are mathematically related
 
**Interference**
What qubit amplitudes do when you add them up (constructive and destructive interference).
 
**Wave function collapse**
A wave function in superposition of a few states is reduced to a single state. Occurs in qubits from measurement.
 
**Error Mitigation**
Add different amounts of noise and extrapolate to what the answer would be if there was no noise
 
**Ket 0 |0> and Ket 1 |1>**
Notation encoding the state of a system. During superposition, a complex linear combination of these states is used.
 
**Ket +**
Qubit is in equal superposition of ket 0 and ket 1, thus has a 50% probability of being each state when measured.
 
**Bell States**
Specific quantum states of two qubits that represent the simplest (and maximal) examples of quantum entanglement
 
**Algorithm**
a step-by-step procedure to perform a calculation, or a sequence of instructions to solve a problem, where each step can be performed on a computer.
 
**Quantum algorithm**
An algorithm that involves entanglement and/or superposition.
A sequence of quantum gates performed on one or more qubits that harness interference to change quantum states that boosts the probability of creating deterministic behaviour from entangled qubits.

## Extra Readings

> The following extra readings provides mathematical explanations of all the important concepts appearing in the roadmap, assuming that the reader has  knowledges in:
- Calculus 2 
- Linear Algebra
- Physics 2
 
### For Stage-Zero

- [The Bloch sphere and Hopf fibrations.pdf](https://github.com/WEHI-ResearchComputing/quantum-computing/files/12505765/The.Bloch.sphere.and.Hopf.fibrations.pdf). 6-pages long reading, that illustrates the mathematical properties of the Bloch Sphere and Hopf with simple examples. 
- [Entanglement and the Power of One Qubit](https://github.com/WEHI-ResearchComputing/quantum-computing/files/12568031/0505213.pdf). An important paper in the field of quantum, researchers looked into a special quantum circuit and its capability to perform a complex task efficiently, even when starting with a barely active quantum bit (qubit).


### For Stage-One
-  [QMT](https://github.com/WEHI-ResearchComputing/quantum-computing/files/12550547/QMT_Chapter1.pdf)
A full chapter in quantum measurement, delivers a solid foundation for this topic.
- [Quantum circuits](https://github.com/WEHI-ResearchComputing/quantum-computing/files/12550667/lecture11.pdf) Lecture slide from USC in topic of Quantum circuits. 
- [Feynman1986](https://github.com/WEHI-ResearchComputing/quantum-computing/files/12568028/Feynman1986_Article_QuantumMechanicalComputers.pdf) Quantum computers explained by Feynman, including logic states.


### For Stage -Two

- [Quantum algorithms](https://github.com/WEHI-ResearchComputing/quantum-computing/files/12550209/766eb82809dd269944b11e838ed1814b_MIT8_06S16_chap5.pdf) 10 pages reading, introducing some main quantum algorithms. 
- [QPE（quantum phase estimation)](https://github.com/WEHI-ResearchComputing/quantum-computing/files/12568097/Quantum_Computing_Lecture_10_2023.pdf). QPE is designed to estimate the phase (or eigenvalue) of a unitary operator associated with a given eigenvector, a crucial algorithm in Quantum Computing. 

### For Stage -Three
> At stage-three it's time to pick a specific direction based on your research interest! So, here's a list of well-clustered impactful papers covering some of the most popular research fields of quantum computing. We broadly divide them into the science behind quantum computing and its applications. 


### Applications of Quantum Computing in Current Research

#### Cluster-A: Quantum Machine Learning
> For cluster-A, since we already have Python packages like QNLP, you can run programming demonstrations on a suitable dataset. We reccomend starting with [Quantum Machine Learning for Data Scientists](https://arxiv.org/pdf/1804.10068.pdf) Kopczyk et al for professionals coming from a data science background. 

Research Area |  Type (research[R]/tutorials[T]/code[C]), relevant research areas, prerequisites | Relevant Links
--- | --- | --- 
Quantum neural networks | Introductory Turorial [T][C] | [Qiskit Community Tutourial on QNN](https://qiskit-community.github.io/qiskit-machine-learning/tutorials/01_neural_networks.html) 
. | Foundational Paper on QNN [R]| [Training Deep Quantum Neural Networks](https://www.nature.com/articles/s41467-020-14454-2) Beer et al. 
.| Transfer learning, Hybrid algorithms [R]|  [“Transfer Learning in Hybrid Classical-Quantum Neural Networks.”](https://quantum-journal.org/papers/q-2020-10-09-340/) Mari et al.


*** |  ***    | ***
--- | --- | --- 
Quantum NLP | Introductory Tutorial [T] | [An introduction to Quantum Natural Language Processing](https://medium.com/qiskit/an-introduction-to-quantum-natural-language-processing-7aa4cc73c674) IBM
 . | Foundational paper in QNLP [R]| [“Quantum Natural Language Processing on Near-Term Quantum Computers.”](http://arxiv.org/abs/2005.04147) K. Meichanetzidis et al 2021[R]
. | Foundational paper [R] |  [“Foundations for Near-Term Quantum Natural Language Processing.”](https://arxiv.org/abs/2012.03755) Coecke et al.
. | Popular Code Repo [C][T] |  ["Lambeq: A High- Level Python Library for Quantum Natural Language Processing"](https://github.com/CQCL/lambeq) Coeke et al
. | Sentiment Analysis, hierarchical clustering [R]| [“How to Make Qubits Speak.”](http://arxiv.org/abs/2107.06776) Coecke et al
.| Text classification, meaning classification, relative pronoun [R]  | [“QNLP in Practice: Running Compositional Models of Meaning on a Quantum Computer.”](http://arxiv.org/abs/2102.12846) Lorenz et al. 


*** |  ***    | ***
--- | --- | --- 
 Quantum Computer Vision | Introductory Tutorial [C][T] | [Qiskit Community Tutorial ](https://qiskit-community.github.io/qiskit-machine-learning/tutorials/11_quantum_convolutional_neural_networks.html)
.| Foundational paper on CNN [R]   | [Quantum convolutional neural networks.](https://arxiv.org/pdf/1810.03787.pdf)  Cong et al. 
. | Foundational paper | [Quanvolutional neural networks: powering image recognition with quantum circuits.](https://arxiv.org/abs/1904.04767) Henderson et al. 
. | | 
.| | - Pesah, Arthur, M. Cerezo, Samson Wang, Tyler Volkoff, Andrew T. Sornborger, and Patrick J. Coles. n.d. “Absence of Barren Plateaus in Quantum Convolutional Neural Networks.” Physical Review X 11 (4): 041011. https://doi.org/10.1103/PhysRevX.11.041011 
.| |- Herrmann, J., Llima, S.M., Remm, A. et al. Realizing quantum convolutional neural networks on a superconducting quantum processor to recognize quantum phases. Nat Commun 13, 4144 (2022). https://doi.org/10.1038/s41467-022-31679-5 

*** |  ***    | ***
--- | --- | --- 
 Quantum Kernel Method | :---: | - Liu, Junyu, Francesco Tacchino, Jennifer R. Glick, Liang Jiang, and Antonio Mezzacapo. 2022. “Representation Learning via Quantum Neural Tangent Kernels.” PRX Quantum 3 (3): 030323. https://doi.org/10.1103/PRXQuantum.3.030323. 
.| | - Schuld, Maria. 2021. “Supervised Quantum Machine Learning Models Are Kernel Methods.” arXiv [quant-Ph]. arXiv. http://arxiv.org/abs/2101.11020. 
.| | - Shirai, Norihito, Kenji Kubo, Kosuke Mitarai, and Keisuke Fujii. 2021. “Quantum Tangent Kernel.” arXiv [quant-Ph]. arXiv. http://arxiv.org/abs/2111.02951. 
.| | - Liu,Y.,Arunachalam,S.&Temme,K.A rigorous and robust quantum speed-up insupervised machine learning. Nat. Phys. 17, 1013–1017 (2021). https://doi.org/10.1038/s41567- 021-01287-z 


#### Cluster-B: Applications of Quantum computing in biology
> To start out in this area we reccomend going through the literature review paper [The prospects of quantum computing in molecular computational biology](https://arxiv.org/abs/2005.12792) Outerial et al. which reviews the discussed problems at a high level. Note that being practical problems, there is more creativity required to design and approach problems and some general prerequisties include design of hamiltonians and basic understanding of lattice models in biophysics. 

 Research Area |  Type (research[R]/tutorials[T]/code[C]), relevant research areas, prerequisites    | Relevant research    
--- | --- | --- 
 Protein Folding  | Quanutm Approximate Optimisation Algorithm [R] | [A quantum alternating operator ansatz with hard and soft constraints for lattice protein folding](https://arxiv.org/pdf/1810.13411.pdf) Fingerhuth et al. 
. | Variational Quantum Eigensolver [R]| [Resource-Efficient Quantum Algorithm for Protein Folding](https://arxiv.org/pdf/1908.02163.pdf) Robert et al. 
.| Variational Quantum Eigensolver, Matlab [T][C]| [Resource-Efficient Quantum Algorithm for Protein Folding Matlab community tutorial](https://www.mathworks.com/help/matlab/math/ground-state-protein-folding-using-variational-quantum-eigensolver-vqe.html#mw_d653153e-02d5-4350-8476-448e19c5b005) 
. | Quantum Annealing [R]| [Coarse-grained lattice protein folding on a quantum annealer](https://arxiv.org/pdf/1811.00713.pdf) Babej et al. 

>According to Outerial et al. in the literature review, quantum computing to solve sequence alignment is still a recently emerging problem area and HMMs which are typically used regarding this problem still don't have a lot of equivalents in research that provide a quantum advantage though it is fast evolving still. 

 *** | ***    | ***    
--- | --- | --- 
 Sequence Alignment | Quantum Pattern recognition, dynamic programming [R]| [Α Quantum Pattern Recognition Method for Improving Pairwise Sequence Alignment](https://www.nature.com/articles/s41598-019-43697-3) Prousalis et al. 
. | QAOA [R]|[ Multi-sequence alignment using the Quantum Approximate Optimization Algorithm](https://arxiv.org/pdf/2308.12103v1.pdf) Madsen et al. 
.| FRQI (Flexible Representation of Quantum Images) [R] | [A biological sequence comparison algorithm using quantum computers](https://arxiv.org/pdf/2303.13608.pdf) Kösoglu-Kind et al. 

 *** | ***    | ***    
--- | --- | --- 
 Protein-DNA binding data|  | 
.| |  


#### Cluster-C Quantum Computing and Natural Sciences
Research Area | Prerequisites    | Relevant research/tutorials  
--- | --- | ---   
Physics | | - Preskill, John. 2022. “The Physics of Quantum Information.” arXiv [quant-Ph]. arXiv. http: //arxiv.org/abs/2208.08064. 
.| | - Eisert, J., M. Cramer, and M. B. Plenio. 2010. “Colloquium: Area Laws for the Entangle- ment Entropy.” Reviews of Modern Physics 82 (1): 277–306. https://doi.org/10.1103/ RevModPhys.82.277 
.| | - Harlow, D. 2016. “Jerusalem Lectures on Black Holes and Quantum Information.” Reviews of Modern Physics 88 (1): 015002. https://doi.org/10.1103/RevModPhys.88.015002 
.| | - Shapoval, Illya, Vincent Paul Su, Wibe de Jong, Miro Urbanek, and Brian Swingle. 2022. “Towards Quantum Gravity in the Lab on Quantum Processors.” arXiv [quant-Ph]. arXiv. http://arxiv.org/abs/2205.14081. 
.| | - Bhattacharyya, Arpan, Lata Kh Joshi, and Bhuvanesh Sundar. 2022. “Quantum Informa- tion Scrambling: From Holography to Quantum Simulators.” The European Physical Journal C 82 (5): 458. https://link.springer.com/article/10.1140/epjc/s10052-022- 10377-y 
.| | - Swingle, Brian. 2018. “Spacetime from Entanglement.” Annual Review of Condensed Mat- ter Physics 9 (1): 345–58. https://www.annualreviews.org/doi/10.1146/annurev- conmatphys-033117-054219 
.| | - Halpern, Nicole Yunger. 2018. “Quantum Steampunk: Quantum Information, Thermody- namics, Their Intersection, and Applications Thereof across Physics.” arXiv [quant-Ph]. arXiv. http://arxiv.org/abs/1807.09786. 
***
Leonard. Three Lectures on Complexity and Black Holes. Springer International Publishing. Accessed August 11, 2022. https://doi.org/10.1007/978-3-030-45109- 7 
- Haferkamp, Jonas, Philippe Faist, Naga B. T. Kothakonda, Jens Eisert, and Nicole Yunger Halpern. 2022. “Linear Growth of Quantum Circuit Complexity.” Nature Physics 18 (5): 528–32. https://doi.org/10.1038/s41567-022-01539-6 




 

### Science of Quantum Computing

#### Cluster-D Quantum Error Correction/Detection 
> **Prerequisites:** Basic understanding of quantum computing principles; Familiarity with error correction concepts in quantum computing.

- **"Surface Codes: Towards Practical Large-Scale Quantum Computation" by Fowler et al. (2012)** - Provides insights into surface codes, a class of quantum error-correcting codes suitable for large-scale quantum computation.
 / Fowler, Austin G., Matteo Mariantoni, John M. Martinis, and Andrew N. Cleland. 2012. “Sur- face Codes: Towards Practical Large-Scale Quantum Computation.” Physical Review. A 86 (3): 032324. https://doi.org/10.1103/PhysRevA.86.032324

- **"How Space and Time Could Be a Quantum Error-Correcting Code" from Quanta Magazine** - Explores the concept of using space and time as quantum error-correcting codes, offering a novel perspective on error correction techniques.
/ How Space and Time Could Be a Quantum Error-Correcting Code.QuantaMagazine.https: //www.quantamagazine.org/how-space-and-time-could-be-a-quantum-error- correcting-code-20190103/

- **"Holographic Spacetime, Black Holes and Quantum Error Correcting Codes: A Review" by Kibe et al. (2022)** - Reviews the relationship between holographic spacetime, black holes, and quantum error correcting codes, offering insights into advanced error correction mechanisms. 
/ Kibe, Tanay, Prabha Mandayam, and Ayan Mukhopadhyay. 2022. “Holographic Spacetime, Black Holes and Quantum Error Correcting Codes: A Review.” The European Physical Journal C 82 (5): 463. https://doi.org/10.1140/epjc/s10052-022-10382-1 

- **"Holographic Quantum Error-Correcting Codes: Toy Models for the Bulk/boundary Correspondence" by Pastawski et al. (2015)** - Presents toy models for holographic quantum error-correcting codes, aiding in understanding the bulk/boundary correspondence in quantum error correction. 
/ Pastawski, Fernando, Beni Yoshida, Daniel Harlow, and John Preskill. 2015. “Holographic Quantum Error-Correcting Codes: Toy Models for the Bulk/boundary Correspondence.” Jour- nal of High Energy Physics 2015 (6). https://doi.org/10.1007/JHEP06(2015)149. 

- **"Error Detection on Quantum Computers Improving the Accuracy of Chemical Calculations" by Urbanek et al. (2020)** - Discusses error detection techniques on quantum computers and their applications in improving the accuracy of chemical calculations.
 / Urbanek, Miroslav, Benjamin Nachman, and Wibe A. de Jong. 2020. “Error Detection on Quantum Computers Improving the Accuracy of Chemical Calculations.” Physical Review. A 102 (2): 022427. https://doi.org/10.1103/PhysRevA.102.022427 

**Additional Resources:**

- **"PyMatching: A Python Package for Decoding Quantum Codes with Minimum-Weight Perfect Matching" by Oscar Higgott (2022)** - Introduces PyMatching, a Python package for decoding quantum codes, which can be useful for implementing error correction algorithms. / Oscar Higgott. 2022. PyMatching: A Python Package for Decoding Quantum Codes with Minimum-Weight Perfect Matching. ACM Transactions on Quantum Computing 3, 3, Article 16 (September 2022), 16 pages. https://doi.org/10.1145/3505637 

- **FlamingPy** - A cross-platform Python library with various backends for efficient simulations of error correction in fault-tolerant quantum computers. https://github.com/XanaduAI/flamingpy 

#### Cluster-E Quantum Computational Complexity
> **Prerequisites:** Basic understanding of quantum mechanics; Familiarity with computational complexity theory

**Relevant Research:**
- Bernstein, Ethan, and Umesh Vazirani. 1997. **“Quantum Complexity Theory.”** SIAM Journal on Computing 26 (5): 1411–73. - This seminal paper lays the foundation for understanding quantum complexity theory, exploring concepts such as quantum Turing machines and complexity classes.  https://doi.org/10.1137/S0097539796300921 

- Watrous, John. 2008.**“Quantum Computational Complexity.”** arXiv [quant-Ph]. - This paper provides an overview of quantum computational complexity, discussing topics like quantum algorithms and complexity classes. arXiv. http: //arxiv.org/abs/0804.3401. 

- Chapman, Shira, and Giuseppe Policastro. 2022. **“Quantum Computational Complexity from Quantum Information to Black Holes and Back.”** The European Physical Journal C 82 (2): 128. - This recent contribution connects quantum computational complexity with broader topics such as quantum information theory and black holes. https://doi.org/10.1140/epjc/s10052-022-10037-1 


### Improvements in quantum computing theory techniques

Generalisation and Overparameterization 
- Larocca, Martin, Nathan Ju, Diego Garc ́ıa-Mart ́ın, Patrick J. Coles, and M. Cerezo. 2021. “Theory of Overparametrization in Quantum Neural Networks.” arXiv [quant-Ph]. arXiv. http://arxiv.org/abs/2109.11676. 
- Caro, Matthias C., Hsin-Yuan Huang, M. Cerezo, Kunal Sharma, Andrew Sornborger, Lukasz Cincio, and Patrick J. Coles. 2022. “Generalization in Quantum Machine Learning from Few Training Data.” Nature Communications 13 (1): 4919. https://www.nature.com/ articles/s41467-022-32550-3 

##### Symmetry in quantum machine learning 
- Larocca, Martin, Frederic Sauvage, Faris M. Sbahi, Guillaume Verdon, Patrick J. Coles, and M. Cerezo. 2022. “Group-Invariant Quantum Machine Learning.” arXiv [quant-Ph]. arXiv. http://arxiv.org/abs/2205.02261. 

## Further Application Ideas
- AI (more power for forward and back propagation) - people with machine learning experience would be helpful
- Neural models - down to molecular scale
- Speed up the time it takes to train or evaluate a machine learning model.
optimize and enhance existing computational algorithms for image classification, traffic management, or product design,
- Bioinformatics has a lot of stochasticity (example alphafolds) which may be able to be tackled better with quantum computers than traditonal
- Good at simulating natural world - quantum behaviour/stochastic behaviour. Might be able to overtake traditional computers best stochastic approximation; Bayesian theory.
- Design and analysis of chemical compounds for medicine and agriculture - Quantum computing will help describe all of the quantum properties of all the atoms in the molecules (difficult computation for traditional computers
- Quantum computers operate using the same properties that its trying to simulate
- DNA sequence alignment - Quantum computing could create synthetic dna sequence with more genetic diversity - using caucasian dna as sample and use other versions to create stochastic process and triangulate how to jump between them -> build a non-european reference genome from WGS. Grab singapore whole genome sequencing and reverse engineer a reference sequencing
- Enable a perfectly secure exchange of private messages,
- ​​Encryption application - Hackers could not copy the encryption key secretly and perfectly due to quantum uncertainty
- Quantum internet - Teleportation of information without physical transmission. Entangled across space or time where changing something about one particle can change another, creating a transmission channel

## Software tools
- Use [Snapshot](https://docs.pennylane.ai/en/stable/code/api/pennylane.Snapshot.html) to inspect quantum circuits and see how they change in each step.
- [Quantum Algorithm Zoo](https://quantumalgorithmzoo.org/) contains a list of algorithms that can inspire you.
- [IBM Quantum Computer](https://quantum-computing.ibm.com/?fbclid=IwAR0qb-Ag2v4OGCOTl_NlsPmsTYOPhP5z9tdQGM2wVcY3h8toa05FBD6ofMY) gives you remote access to quantum computing technology.

## Technical diary
- [How to install python](https://www.youtube.com/watch?v=M323OL6K5vs)
- [How to install PennyLane | PennyLane Tutorial](https://youtube.com/watch?v=RDdYapLntbE)
- When "jupyter command can not be found", click [here](https://stackoverflow.com/questions/35313876/after-installing-with-pip-jupyter-command-not-found) because the issue may be you have python3 and not python installed.
- [Qiskit - Machine Learning Tutorials](https://qiskit-community.github.io/qiskit-machine-learning/tutorials/index.html)

## List of questions/future topics for exploration
- How do you entangle qubits?
- Can you detangle qubits, or interfere with the quantum state of one of the entangled qubits to see if that affects the entanglement?
- Is there downside in creating a highly entangled (lots of qubit) system?
- Why does measuring qubit state collapse the system?





***
