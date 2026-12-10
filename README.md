## Hi, I'm Sharif

I'm a CS undergrad at IIIT Hyderabad and a researcher at CVIT, where I work with Prof. C. V. Jawahar and Prof. Vinay P. Namboodiri on sign language avatars. Most of my time goes into getting Indian Sign Language onto ordinary web pages. Outside research, I enjoy systems programming in C and data work in Python and SQL.

[Email](mailto:masthansharif.shaik@students.iiit.ac.in) · [LinkedIn](https://www.linkedin.com/in/masthan-sharif-shaik-b292b0320/) · [SignPlug](https://sharif-commits.github.io/SignPlug/)

### Research

**SignPlug: ISL Plugin for the Web**<br>
ICVGIP 2026 (accepted), first author<br>
<sub>M. S. Shaik, M. R. U. Rahman, A. S. Rathore, S. Mazumder, C. V. Jawahar, V. P. Namboodiri</sub>

SignPlug turns a sentence into a 3D avatar signing it in Indian Sign Language, right in the browser. Nothing to install, and no GPU needed on the viewer's side.

- We reconstructed SMPL-X poses from the ISLRTC dictionary videos and fixed them by hand in Gizmo, an annotation tool we built for this. That gave us a dictionary of 1,000 signs with body, hand and finger motion.
- The manual correction raised Top-1 retrieval against the real signers' videos from 10.2% to 35.2%.
- A sentence is ready in 0.13 s for 2 glosses and 1.42 s for 20, and it plays at 25 FPS, the frame rate of the source videos.
- In a study with 11 Deaf and hard-of-hearing signers, 88.8% of avatar sentences were identified correctly out of four choices (chance is 25%).

[Project page](https://sharif-commits.github.io/SignPlug/) · [Code](https://github.com/IIITH-Research/SignPlug) · [See it on a sample webpage](https://sharif-commits.github.io/SignPlug/islrtc/)

### Projects

**Data and ML**

- **[Data Analytics projects](https://github.com/sharif-commits/data-analytics-projects)**: four projects in Python and SQL. A movie recommender from association rules, with FP-growth and Apriori written from scratch; a Snowflake-schema warehouse in DuckDB; a data cube with in-memory and out-of-core BUC, checked against DuckDB; and statistical EDA.
- **[Biased MNIST](https://github.com/sharif-commits/Precog-Task-CV)**: a deliberately biased MNIST that pushes CNNs into shortcut learning. I diagnosed the shortcut with probing and Grad-CAM, reduced it with custom loss penalties, and tested the models against adversarial attacks.
- **[String matching on DNA](https://github.com/sharif-commits/Subproblem-solvers)**: benchmarks KMP, Boyer-Moore, Shift-Or, Ukkonen suffix trees and Levenshtein distance for finding gene motifs in synthetic and real *E. coli* DNA, comparing speed, memory and preprocessing cost.

**Systems, in C**

- **[C-Shark](https://github.com/sharif-commits/C-Shark)**: a terminal packet sniffer on libpcap. Live capture, BPF filters, decoding from Ethernet up through IP, TCP and UDP, and session inspection after capture.
- **[Distributed file system](https://github.com/sharif-commits/File-System)**: a name server, several storage servers and clients, talking over a protocol I designed.
- **[C-shell](https://github.com/sharif-commits/C-shell)**: a Unix-style shell from scratch, with its own parser, built-ins (`hop`, `reveal`, `log`), background jobs and job control.

**Web and testing**

- **[Felicity event management](https://github.com/sharif-commits/DASS-A1)** ([live](https://dass-a1-frontend-peach.vercel.app)): a MERN app for a college fest with participant, organizer and admin roles, QR tickets, merch payment approval, CSV exports and a real-time forum.
- **[Software testing](https://github.com/sharif-commits/DASS-A2)**: white-box tests and pylint cleanup for a Monopoly-style game, integration tests, and black-box API tests against a Dockerized shopping-cart service.

### Tools I use

**Languages:** C, C++, Python, SQL, JavaScript, Bash<br>
**Data and ML:** pandas, NumPy, SciPy, DuckDB, PyTorch, Jupyter<br>
**Vision and graphics:** SMPL-X, Three.js, OpenCV, MediaPipe<br>
**Web:** React, Node.js, Express, MongoDB, Flask, Socket.IO<br>
**Systems:** Linux, libpcap, Docker, Git, pytest, LaTeX
