1. What is Git and why use it?
Git is a version control system that tracks changes in code. It helps developers collaborate, manage revisions, and roll back errors efficiently.

2. How do you push code to GitHub?
Using Git CLI:

bash
git add .
git commit -m "your message"
git push origin main
3. What is GitHub Pages?
GitHub Pages is a free hosting service that lets you publish static websites directly from a GitHub repository.

4. Difference between static and dynamic websites?
Static: Fixed content (HTML, CSS, JS), no server-side logic.

Dynamic: Content changes based on user input or server-side processing (e.g., PHP, Node.js).

5. How do you revert commits in Git?
Use:

bash
git revert <commit-id>
Or reset:

bash
git reset --hard <commit-id>
6. What is branching in Git?
Branching lets you work on different versions of a project simultaneously. Commonly used for features, bug fixes, or experiments.

7. Explain pull requests.
A pull request is a request to merge changes from one branch into another. It allows code review and collaboration before merging.

8. How to resolve merge conflicts?
Open the conflicting files, manually fix the differences, then:

bash
git add .
git commit
9. How to host a website for free?
Use GitHub Pages, Netlify, or Vercel. GitHub Pages is ideal for static sites and integrates directly with your GitHub repo.

10. What is continuous deployment?
It’s an automated process where every code change is tested and deployed to production without manual intervention.