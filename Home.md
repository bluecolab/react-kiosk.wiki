Welcome to the react-kiosk wiki!

Builds are done via [GitHub Actions](https://docs.github.com/en/actions).

# Deployment (intial setup)
1. Fork the repo
2. Rename `.github/workflows/build-kiosk.yml` to `.github/workflows/.build-kiosk.yml`.
3. Commit and push to repo
4. Rename back `.github/workflows/.build-kiosk.yml` to `.github/workflows/build-kiosk.yml`.
5. Commit and push to repo
6. This should start an automatic build process on GitHub, wait for it to finish
7. Go to `Settings > Pages > Build and Deployment`. Under source, have deploy from branch selected. Under branch have gh-pages selected and hit Save.
8. Final settings should look like this:
![image](https://github.com/user-attachments/assets/0419188c-a441-446f-a84a-ebcbdc386c81)
9. Leet the deployment process finish, your kiosk should be serving at [username].github.io/[repo name].

# Future Deployments
1. A push to the main branch in any file will trigger the GitHub Action to build and deploy the project; no manual steps needed.
2. If build get stuck: `Actions`, go to the stuck build. Click on it and hit `Cancel Action`. 
3. Push a change or [manually trigger a rebuild](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/manually-running-a-workflow).