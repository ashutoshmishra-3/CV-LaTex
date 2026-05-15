%-------------------------
% Resume in Latex
% Author
% License : MIT
%------------------------

%---- Required Packages and Functions ----

\documentclass[a4paper,11pt]{article}
\usepackage{latexsym}
\usepackage{xcolor}
\usepackage{float}
\usepackage{ragged2e}
\usepackage[empty]{fullpage}
\usepackage{wrapfig}
\usepackage{lipsum}
\usepackage{tabularx}
\usepackage{titlesec}
\usepackage{geometry}
\usepackage{marvosym}
\usepackage{verbatim}
\usepackage{enumitem}
\usepackage[hidelinks]{hyperref}
\usepackage{fancyhdr}
\usepackage{fontawesome5}
\usepackage{multicol}
\usepackage{graphicx}
\usepackage{cfr-lm}
\usepackage[T1]{fontenc}
\setlength{\multicolsep}{0pt} 
\pagestyle{fancy}
\fancyhf{} % clear all header and footer fields
\fancyfoot{}
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}
\geometry{left=1.4cm, top=0.8cm, right=1.2cm, bottom=1cm}
% Adjust margins
%\addtolength{\oddsidemargin}{-0.5in}
%\addtolength{\evensidemargin}{-0.5in}
%\addtolength{\textwidth}{1in}
\usepackage[most]{tcolorbox}
\tcbset{
	frame code={}
	center title,
	left=0pt,
	right=0pt,
	top=0pt,
	bottom=0pt,
	colback=gray!20,
	colframe=white,
	width=\dimexpr\textwidth\relax,
	enlarge left by=-2mm,
	boxsep=4pt,
	arc=0pt,outer arc=0pt,
}

\urlstyle{same}
\hypersetup{
colorlinks=true,
urlcolor=blue
}

\raggedright
\setlength{\tabcolsep}{0in}

% Sections formatting
\titleformat{\section}{
  \vspace{-4pt}\scshape\raggedright\large
}{}{0em}{}[\color{black}\titlerule \vspace{-7pt}]

%-------------------------
% Custom commands
\newcommand{\resumeItem}[2]{
  \item{
    \textbf{#1}{\hspace{0.5mm}#2 \vspace{-0.5mm}}
  }
}

\newcommand{\resumePOR}[3]{
\vspace{0.5mm}\item
    \begin{tabular*}{0.97\textwidth}[t]{l@{\extracolsep{\fill}}r}
        \textbf{#1}\hspace{0.3mm}#2 & \textit{\small{#3}} 
    \end{tabular*}
    \vspace{-2mm}
}

\newcommand{\resumeSubheading}[4]{
\vspace{0.5mm}\item
    \begin{tabular*}{0.98\textwidth}[t]{l@{\extracolsep{\fill}}r}
        \textbf{#1} & \textit{\footnotesize{#4}} \\
        \textit{\footnotesize{#3}} &  \footnotesize{#2}\\
    \end{tabular*}
    \vspace{-2.4mm}
}

\newcommand{\resumeProject}[4]{
\vspace{0.5mm}\item
    \begin{tabular*}{0.98\textwidth}[t]{l@{\extracolsep{\fill}}r}
        \textbf{#1} & \textit{\footnotesize{#3}} \\
        \footnotesize{\textit{#2}} & \footnotesize{#4}
    \end{tabular*}
    \vspace{-2.4mm}
}

\newcommand{\resumeSubItem}[2]{\resumeItem{#1}{#2}\vspace{-4pt}}

% \renewcommand{\labelitemii}{$\circ$}
\renewcommand{\labelitemi}{$\vcenter{\hbox{\tiny$\bullet$}}$}

\newcommand{\resumeSubHeadingListStart}{\begin{itemize}[leftmargin=*,labelsep=0mm]}
\newcommand{\resumeHeadingSkillStart}{\begin{itemize}[leftmargin=*,itemsep=1.7mm, rightmargin=2ex]}
\newcommand{\resumeItemListStart}{\begin{justify}\begin{itemize}[leftmargin=3ex, rightmargin=2ex, noitemsep,labelsep=1.2mm,itemsep=0mm]\small}

\newcommand{\resumeSubHeadingListEnd}{\end{itemize}\vspace{2mm}}
\newcommand{\resumeHeadingSkillEnd}{\end{itemize}\vspace{-2mm}}
\newcommand{\resumeItemListEnd}{\end{itemize}\end{justify}\vspace{-2mm}}
\newcommand{\cvsection}[1]{%
\vspace{2mm}
\begin{tcolorbox}
    \textbf{\large #1}
\end{tcolorbox}
    \vspace{-4mm}
}

\newcolumntype{L}{>{\raggedright\arraybackslash}X}%
\newcolumntype{R}{>{\raggedleft\arraybackslash}X}%
\newcolumntype{C}{>{\centering\arraybackslash}X}%
%---- End of Packages and Functions ------

%-------------------------------------------
%%%%%%  CV STARTS HERE  %%%%%%%%%%%
%%%%%% DEFINE ELEMENTS HERE %%%%%%%
\newcommand{\name}{Ashutosh Mishra} % Your Name
\newcommand{\course}{MCA} % Your Program
\newcommand{\roll}{25155100032} % Your Roll No.
\newcommand{\phone}{9454751887} % Your Phone Number
\newcommand{\emaila}{ashutoshmishra20032005@gmail.com} %Email 1





\begin{document}
\fontfamily{cmr}\selectfont
%----------HEADING-----------------


\parbox{2.35cm}{%
\includegraphics[width=2.3cm,clip]{img.jpeg}}
\parbox{\dimexpr\linewidth-2.8cm\relax}{
\begin{tabularx}{\linewidth}{L r} \\
  \textbf{Ashutosh Mishra} & {\raisebox{0.0\height}{\footnotesize \faPhone}\ +91-9454751887}\\
  {Roll No.: 25155100032} & \href{mailto:\emaila}{\raisebox{0.0\height}{\footnotesize \faEnvelope}\ {ashutoshmishra200320005@gmail.com}}\\
  {MCA (Master Of Computer Application)}  &  \href{https://github.com/ashutoshmishra-3}{\raisebox{0.0\height}{\footnotesize \faGithub}\ {GitHub Profile}}\\
  
{Chhatrapati Shahu Ji Maharaj University, Kanpur } & \href{https://in.linkedin.com/in/ashutosh-mishra-b41907315}{\raisebox{0.0\height}{\footnotesize \faLinkedin}\ { LinkedIn profile}}
\end{tabularx}
}
% \parbox{3.0cm}{%
% \flushright \includegraphics[width=2cm,clip]{nitp_logo.png}
% }

%------------objective or professional summary-----------
\section{\textbf{Professional Summary}}
{Motivated and detail-oriented MCA student with a strong foundation in Python, SQL, and front-end web technologies. Demonstrated problem-solving abilities through hands-on projects and recognized with 5-star badges in Python and SQL on HackerRank. Eager to contribute to dynamic development teams and grow in software engineering, data handling, and full-stack development roles.
}
\vspace{-5.5mm}
\vspace{0.2cm}





%-----------EDUCATION-----------
\section{\textbf{Education}}
  \resumeSubHeadingListStart
    \resumeSubheading
      {Chhatrapati Shahu Ji Maharaj University, Kanpur}{CGPA: 8.36}
      {Master Of Computer Application}{2025}
      \resumeSubheading
      {Chhatrapati Shahu Ji Maharaj University, Kanpur} {CGPA: 8.18}
      {BSc (IT)}
{2022-2025}
    \resumeSubheading
      {Kendriya Vidyalaya No. 1, Armapur Kanpur}{Percentage: 67.4}
      {Intermediate Central Board of Secondary Education}
{2022}
    \resumeSubheading
      {Kendriya Vidyalaya No.1, Armapur Kanpur}{Percentage: 76.4}
      {Highschool Central Board of Secondary Education}{2020}
  \resumeSubHeadingListEnd
\vspace{-5.5mm}
%




%-----------PROJECTS-----------------
\section{\textbf{Personal Projects}}
\resumeSubHeadingListStart

    \resumeProject
      {Curriculum vitae \href {https://github.com/ashutoshmishra-3/CV-LaTex} {   View Project}}
      {Created this CV using \textbf{LaTeX} for a clean and professional layout.}

 %Project Name, Location Name
      {Feb-2026} %Event Dates

      \resumeItemListStart
        \item {Tools \& technologies used: LaTeX}
        \item {Engineered a professional resume presentation utilizing LaTeX, achieving 90\% reduction in formatting errors and enhancing overall document clarity for hiring managers. }
    \resumeItemListEnd
    \vspace{-2mm}
    
    \resumeProject
      {Research Project   \href {https://github.com/ashutoshmishra-3/Research-Project} {   View Project}}
      {Was Your Information Found On Dark Web} %Project Name, Location Name
      {2025} %Event Dates

      \resumeItemListStart
        \item {Tools \& technologies used: Tor Browser}
        \item { Conducted a research project on detecting personal data exposure on the Dark Web, analyzing data breach sources, monitoring techniques, and methods to assess risks and recommend preventive cybersecurity measures. }
    \resumeItemListEnd
    \vspace{-2mm}

    \resumeProject
      {Personal Portfolio Website} %Project Name
      {Developed a fully responsive personal portfolio using HTML, CSS, and JavaScript} %Project Name, Location Name
      {2025} %Event Dates

      \resumeItemListStart
        \item {Tools \& technologies used: HTML, CSS, JS}
        \item {Sections include: About Me, Projects, Skills, Contact Form}
    \resumeItemListEnd
    \vspace{-2mm}

    \resumeProject
      {SQL-Based Data Analysis Project} %Project Name
      {Designed and executed SQL queries on a University database} %Project Name, Location Name
      {2024} %Event Dates

      \resumeItemListStart
        \item {Tools \& technologies used: SQL, MySQL, Python}
        \item {Performed data retrieval, filtering, aggregation, and joins. Focused on query optimization and data interpretation}
    \resumeItemListEnd
    \vspace{-2mm}
    
    
    

    
  \resumeSubHeadingListEnd
\vspace{-5.5mm}



%-----------Research Publication-----------
\section{\textbf{Research Publication}}
\vspace{-0.4mm}
\resumeSubHeadingListStart

\resumePOR
{AI-Enabled Blockchain for Secure Industrial IoT: Global Trends, Challenges, and Future Directions}

\newline
{Accepted for Publication} {2026}
\newline \\
{Research focused on integrating Artificial Intelligence and Blockchain technologies to enhance security, scalability, and reliability in Industrial IoT environments.}\\


\resumeSubHeadingListEnd
\vspace{-5.5mm}






%-----------Technical skills-----------------
\section{\textbf{Technical Skills and Interests}}
 \begin{itemize}[leftmargin=0.05in, label={}]
    \small{\item{
     \textbf{Languages}{: Python, Java, SQL, LaTeX, HTML, CSS, JavaScript (Basics)} \\
     \textbf{Developer Tools}{: Git, GitHub, Maple, Docker (basic)} \\
     \textbf{Frameworks}{: Bootstrap, VS Code, MySQL, Git, Jupyter Notebook} \\
     \textbf{Cloud/Databases}{: MySQL, SQLite} \\
     \textbf{Soft Skills}{: Problem Solving, Teamwork, Communication, Time Management} \\
     \textbf{Coursework}{: Object Oriented Programming, Data Structures and Algorithms, Operating Systems, Database Management Systems, Computer Networks, Artificial Intelligence}\\
    }}
 \end{itemize}
 \vspace{-16pt}



\newpage



%------------Certifications-----------
\section{\textbf{Certifications}}
\vspace{-0.4mm}
\resumeSubHeadingListStart
\resumePOR{5-Star Badge in Python— } % certificate 
    {HackerRank      \href {https://www.hackerrank.com/certificates/iframe/8a980a967967} {   View Certificate}}
    %{2024} %when

\resumePOR{5-Star Badge in SQL— } % certificate 
    {HackerRank         \href {https://www.hackerrank.com/certificates/iframe/83bd7ae1bd41} {   View Certificate}}
    %{2024} %when

\resumeSubHeadingListEnd
\vspace{-5mm}




%-----------Positions of Responsibility-----------------
\section{\textbf{Positions of Responsibility}}
\vspace{-0.4mm}
\resumeSubHeadingListStart
\resumePOR{Member Student Council,} %position
{Chhatrapati Shahu Ji Maharaj University, Kanpur}%club, event
{2025-Present}%tenure period 
\resumePOR{Class Representative, } % Position
    {MCA, UIET-4 CSJMU, Kanpur} %Club,Event
    {July/2025-Present} %Tenure Period
\resumePOR{Student Placement Coordinator, } % Position
    {School Of Basic Science CSJMU, Kanpur} %Club,Event
    {June-2024—June-2025} %Tenure Period
\resumePOR{Member,}%position
{Coding Club, CSJMU}%club, event 
{2023-Present}
\resumeSubHeadingListEnd
\vspace{-5mm}




%-----------Achievements-----------------
\section{\textbf{Achievements}}
\vspace{-0.4mm}
\resumeSubHeadingListStart
\resumePOR{CS Education Week,} % Award
    {Organized CS Education Week to promote computer science awareness.} % Event
    {14/12/2025—18/12/2025} %Event Year

\resumePOR{Mr. Fresher,}%Award
{School Of Basic Science} %Event
{2022}%Event year
    
\resumePOR{KVS National,} % Award
    { Represented Lucknow Region (KVS) at the KVS National Sports Meet (Archery).
    } % Event
    {2020} %Event Year
\resumeSubHeadingListEnd
\vspace{-5mm}
\setlength{\footskip}{4.08003pt}

%-----------declaration-------------------
\section{\textbf{Declaration}}
{I hereby declare that the above information is correct and true to the best of my knowledge.}
\newline
\textbf{Place}{: Kanpur}
\newline
\textbf{Signature}{: Ashutosh Mishra}

  %-------------------------------------------
\end{document}




