\documentclass[letterpaper,10pt]{article}

\usepackage{latexsym}
\usepackage[empty]{fullpage}
\usepackage{titlesec}
\usepackage{marvosym}
\usepackage[usenames,dvipsnames]{color}
\usepackage{verbatim}
\usepackage{enumitem}
\usepackage[pdftex, hidelinks]{hyperref}
\usepackage{fancyhdr}
\usepackage{fontawesome5}

\pagestyle{fancy}
\fancyhf{}
\fancyfoot{}
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}

% Tight Margins to fit everything on 1 page
\addtolength{\oddsidemargin}{-0.6in}
\addtolength{\evensidemargin}{-0.6in}
\addtolength{\textwidth}{1.2in}
\addtolength{\topmargin}{-.7in}
\addtolength{\textheight}{1.4in}

\urlstyle{same}
\raggedbottom
\raggedright
\setlength{\tabcolsep}{0in}

% Section formatting
\titleformat{\section}{
  \vspace{-12pt}\scshape\raggedright\large
}{}{0em}{}[\color{black}\titlerule \vspace{-4pt}]

% Custom commands for proper bullets
\newcommand{\resumeItem}[1]{
  \item\small{{#1 \vspace{-1.5pt}}}
}

\newcommand{\resumeSubheading}[4]{
  \vspace{-1pt}\item
    \begin{tabular*}{0.97\textwidth}{l@{\extracolsep{\fill}}r}
      \textbf{#1} & #2 \\
      \textit{\small#3} & \textit{\small #4} \\
    \end{tabular*}\vspace{-6pt}
}

% Standard Bullet Point Formatting
\newcommand{\resumeItemListStart}{\begin{itemize}[label=$\bullet$, leftmargin=0.15in, itemsep=0pt, parsep=1pt]} 
\newcommand{\resumeItemListEnd}{\end{itemize}\vspace{-2pt}}
\newcommand{\resumeSubHeadingListStart}{\begin{itemize}[leftmargin=*,label={}, itemsep=0pt]}
\newcommand{\resumeSubHeadingListEnd}{\end{itemize}\vspace{-5pt}}

%-------------------------------------------
%%%%%%  CV STARTS HERE  %%%%%%%%%%%%%%%%%%%%%

\begin{document}

%----------HEADING-----------------
\begin{center}
    \textbf{\Huge Harshad Thakur} \\ \vspace{2pt}
    \small 
    \faPhone \ +91-8629947006 \ $|$ \ 
    \href{mailto:harshadthakur0729@email.com}{\faEnvelope \ \underline{harshadthakur0729@email.com}} \ $|$ \ 
    \faMapMarker \ India \\ \vspace{2pt}
    \href{https://www.linkedin.com/in/harshad-t-9631b822b/}{\faLinkedin \ LinkedIn} \ $|$ \ 
    \href{https://github.com/Harshthakur0729}{\faGithub \ GitHub} \ $|$ \ 
    \href{https://harshthakur0729.github.io/Portfolio/}{\faGlobe \ Portfolio}
\end{center}

%-----------EDUCATION-----------------
\section{Education}
\resumeSubHeadingListStart
  \resumeSubheading
    {Oriental College of Technology}{Bhopal, MP}
    {Bachelor of Technology in Computer Science}{Oct 2021 -- Jun 2025}
  \resumeSubheading
    {Gov. Model School}{New Harsud, MP}
    {Higher Secondary Education (12th)}{March 2021}
  \resumeSubheading
    {Arihant Public School}{New Harsud, Chhanera}
    {Secondary Education (10th)}{March 2019}
\resumeSubHeadingListEnd

%-----------SKILLS-----------------
\section{Skills Summary}
\begin{itemize}[leftmargin=0.15in, label={$\bullet$}, itemsep=0pt, parsep=0pt]
    \small{\item{
     \textbf{Languages}{: JavaScript, TypeScript, HTML, CSS, MongoDB}
    }\item{
     \textbf{Libraries \& Frameworks}{: React.js, Node.js, Express.js, Redux, Socket.IO, Tailwind CSS, Cloudinary, Mongoose, JWT, bcrypt, Google Auth, GSAP, EJS}
    }\item{
     \textbf{Tools \& Soft Skills}{: NPM, Vite, Git, Render, Netlify, Problem Solving, Team Management, Decision Making}
    }}
\end{itemize}
\vspace{-12pt}

%-----------WORK EXPERIENCE-----------------
\section{Work Experience}
\resumeSubHeadingListStart
  \resumeSubheading
    {Logical Soft Tech Pvt. Ltd.}{Indore, India}
    {MERN Developer Internship \href{https://jobneta.com/}{(Link)}}{Jun 2025 -- Sep 2025}
    
    \textbf{\small Jobneta}
    \resumeItemListStart
      \resumeItem{Redesigned and optimized the frontend UI with smooth animations and dynamic job-detail rendering to improve user engagement.}
      \resumeItem{Enhanced candidate login flow along with header navigation and footer structure for better usability and faster page transitions.}
      \resumeItem{Implemented optimized React component rendering and efficient state handling to reduce load time and improve overall performance.}
      \resumeItem{Collaborated on integrating backend APIs with the frontend to ensure seamless data flow and real-time job status updates.}
    \resumeItemListEnd

    \textbf{\small Quiz Admin Panel}
    \resumeItemListStart
      \resumeItem{Developed an admin dashboard to create quizzes, manage questions, evaluate responses, and control quiz workflows.}
      \resumeItem{Implemented result analysis features showing marks, attempt status, and quiz insights for improved decision-making.}
      \resumeItem{Improved admin panel responsiveness and speed by optimizing API calls, component reusability, and frontend data flow.}
      \resumeItem{Integrated secure authentication for admin access and managed database schemas for complex quiz structures.}
    \resumeItemListEnd
\resumeSubHeadingListEnd

%-----------PROJECTS-----------------
\section{Projects}
\resumeSubHeadingListStart
  \resumeSubheading
    {Media-Chat || Full Stack Project \href{https://chat-application-now.netlify.app/login}{(Link)}}{}
    {MERN Stack}{Sep 2025 -- Present}
    \resumeItemListStart
      \resumeItem{Improved real-time chat performance and scalability by optimizing Socket.IO with Redis-backed message handling, reducing latency under high user load.}
      \resumeItem{Strengthened application security using bcrypt-hashed passwords, JWT authentication, cookies, and encrypted messaging to protect user data.}
      \resumeItem{Optimized media upload efficiency and server load by integrating Cloudinary with Multer storage, storing only secure media URLs in MongoDB.}
      \resumeItem{Enhanced user experience with an email-based password reset system using secure codes, plus a responsive React + Tailwind UI with notifications.}
    \resumeItemListEnd

  \resumeSubheading
    {Car-Rental || Full Stack Project for Client \href{https://car-rent-idr.netlify.app/login}{(Link)}}{}
    {MERN Stack}{Oct 2025 -- Present}
    \resumeItemListStart
      \resumeItem{Enhanced admin decision-making by implementing an analytics dashboard showing total rentals, profit, and loss in interactive graphical formats.}
      \resumeItem{Implemented an automated data export feature where admins can download car and user records in Excel format, sent directly to the admin's email.}
      \resumeItem{Improved system control and security by introducing role-based access, allowing only the main admin to manage sub-admin accounts.}
      \resumeItem{Optimized media upload performance using Cloudinary for fast image/video uploads while securely storing URLs in MongoDB.}
      \resumeItem{Strengthened data protection by encrypting user documents and booking information to prevent unauthorized access.}
      \resumeItem{Increased platform flexibility by building dynamic backend-driven configurations, enabling easy updates without redeployment.}
    \resumeItemListEnd
\resumeSubHeadingListEnd

%-----------CERTIFICATIONS-----------------
\section{Certifications}
\vspace{2pt}
\resumeSubHeadingListStart
    \item
    \begin{tabular*}{0.97\textwidth}{l@{\extracolsep{\fill}}r}
      \small Web Development Internship with Coincent \href{https://drive.google.com/file/d/1UsCwrXgzvawpW8V_x2iO1Pdi3kZI9-uJ/view?usp=sharing}{(Link)} & \small Nov 2022 -- Jan 2023 \\
      \small Front-End Web Development \href{https://drive.google.com/file/d/1PHy5NOuSwICKkJD9A9wkrZEUlnmz3oib/view?usp=sharing}{(Link)} & \small Mar 2022 -- Jun 2022 \\
      \small Back-End Web Development \href{https://drive.google.com/file/d/1Of-6J5dbbs_-IWrnQSmHA8xdJTI5jZ7c/view?usp=sharing}{(Link)} & \small Sep 2024 -- Jan 2025 \\
      \small MERN Developer Internship at Logical Soft Tech \href{https://drive.google.com/file/d/1u8sF46p2ig0j3qoNBiayY6IRL6nAux1-/view?usp=sharing}{(Link)} & \small Jun 2025 -- Sep 2025 \\
    \end{tabular*}
\resumeSubHeadingListEnd

\end{document}


