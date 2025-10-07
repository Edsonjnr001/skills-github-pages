Course Enrollment and Grade Management System (Java)

Overview
This project implements a simple university course enrollment and grade management system in Java. It demonstrates:
- Encapsulation via private fields with public getters/setters
- Instance methods that mutate object state
- Static variables/methods for tracking global state across instances
- A command-line administrator interface for interactive operations

Project Structure
- src/university/Student.java: Student entity with enrollment and grading behavior
- src/university/Course.java: Course entity with capacity management and static enrollment tracking
- src/university/CourseManagement.java: Static facade for managing courses, enrollment, and overall grades
- src/university/AdminCLI.java: Interactive CLI for administrators

How Static State Is Used
- Course.totalEnrolledStudents (static int): counts total enrollments across all Course instances. Incremented when a student enrolls in any course via Course.enroll.
- Course.getTotalEnrolledStudents(): returns the aggregate count across all courses.
- CourseManagement.studentIdToOverallGrade (private static Map): caches each student's overall grade (average of assigned course grades). Updated whenever a grade is assigned or recalculated.

Key Behaviors
- Student.enrollInCourse(Course): enrolls a student, delegating capacity checks to Course.enroll.
- Student.assignGrade(Course, double): assigns a grade for an enrolled course (0–100 validation).
- Course.enroll(Student): enforces max capacity and updates the static total enrollment counter.
- CourseManagement.addCourse(...): creates and stores Course instances.
- CourseManagement.enrollStudent(Student, Course): enrolls via Student method to emphasize encapsulation.
- CourseManagement.assignGrade(...): delegates to Student and refreshes cached overall grade.
- CourseManagement.calculateOverallGrade(Student): computes and stores the student's average grade.

Run Instructions
1) Compile
   javac -d out $(find src -name "*.java")

2) Run
   java -cp out university.AdminCLI

CLI Menu
1) Add new course
2) Enroll student in course
3) Assign grade to student
4) Calculate overall grade for a student
5) List courses
6) Exit

Notes
- Student ID is immutable (getter only); name is mutable via setName.
- Total enrolled students is the count of successful enrollments across all courses (not unique students).
- Errors such as invalid inputs or capacity limits are surfaced as messages in the CLI.

<header>

<!--
  <<< Author notes: Course header >>>
  Include a 1280×640 image, course title in sentence case, and a concise description in emphasis.
  In your repository settings: enable template repository, add your 1280×640 social image, auto delete head branches.
  Add your open source license, GitHub uses MIT license.
-->

# GitHub Pages

_Create a site or blog from your GitHub repositories with GitHub Pages._

</header>

<!--
  <<< Author notes: Step 1 >>>
  Choose 3-5 steps for your course.
  The first step is always the hardest, so pick something easy!
  Link to docs.github.com for further explanations.
  Encourage users to open new tabs for steps!
-->

## Step 1: Enable GitHub Pages

_Welcome to GitHub Pages and Jekyll :tada:!_

The first step is to enable GitHub Pages on this [repository](https://docs.github.com/en/get-started/quickstart/github-glossary#repository). When you enable GitHub Pages on a repository, GitHub takes the content that's on the main branch and publishes a website based on its contents.

### :keyboard: Activity: Enable GitHub Pages

1. Open a new browser tab, and work on the steps in your second tab while you read the instructions in this tab.
1. Under your repository name, click **Settings**.
1. Click **Pages** in the **Code and automation** section.
1. Ensure "Deploy from a branch" is selected from the **Source** drop-down menu, and then select `main` from the **Branch** drop-down menu.
1. Click the **Save** button.
1. Wait about _one minute_ then refresh this page (the one you're following instructions from). [GitHub Actions](https://docs.github.com/en/actions) will automatically update to the next step.
   > Turning on GitHub Pages creates a deployment of your repository. GitHub Actions may take up to a minute to respond while waiting for the deployment. Future steps will be about 20 seconds; this step is slower.
   > **Note**: In the **Pages** of **Settings**, the **Visit site** button will appear at the top. Click the button to see your GitHub Pages site.

<footer>

<!--
  <<< Author notes: Footer >>>
  Add a link to get support, GitHub status page, code of conduct, license link.
-->

---

Get help: [Post in our discussion board](https://github.com/orgs/skills/discussions/categories/github-pages) &bull; [Review the GitHub status page](https://www.githubstatus.com/)

&copy; 2023 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

</footer>
