## 1. Generate a github token.
Go to <your_profile> -> Settings -> Developer Settings -> Personal Access Token -> Tokens -> Generate it with such options
<img width="844" alt="image" src="https://github.com/IvanBezrukavyi/ts-playwright/assets/23241358/389b4f10-9a9b-49bc-9ad5-cbd2a0304746">

## 2. Change Workflow Permissions.
Go to <your_repo> -> Settings -> Actions -> Change workflow permission
<img width="1255" alt="image" src="https://github.com/IvanBezrukavyi/ts-playwright/assets/23241358/fea7c1bb-3fd1-4e82-b723-af2da425e220">
## 3. Add a build page to your repo
<img width="1203" alt="image" src="https://github.com/IvanBezrukavyi/ts-playwright/assets/23241358/722d186e-ac7e-4932-b555-e3b05cee3b24">

## 4. Add needed code snippet to workflow.

Open your workflow.yml file and add this code snippet or investigate this [wiki](https://github.com/marketplace/actions/allure-report-with-history)

     `- name: Get Allure history
        uses: actions/checkout@v2
        if: always()
        continue-on-error: true
        with:
          ref: gh-pages
          path: gh-pages
  
      - name: Allure Report action from marketplace
        uses: simple-elf/allure-report-action@master
        if: always()
        #id: allure-report
        with:
          allure_results: allure-results
          gh_pages: gh-pages
          allure_report: allure-report
          allure_history: allure-history
  
      - name: Deploy report to Github Pages
        if: always()
        uses: peaceiris/actions-gh-pages@v2
        env:
          PERSONAL_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          PUBLISH_BRANCH: gh-pages
          PUBLISH_DIR: allure-history`
## 5. Push your changes to your branch and wait build completion
## 6. Verify the presence of the new branch
<img width="640" alt="image" src="https://github.com/IvanBezrukavyi/ts-playwright/assets/23241358/2f7caa90-90ee-4a75-a8d0-b26a5f8c6268">
## 7. Verify the presence of 'Deployments' section in your repo
<img width="1513" alt="image" src="https://github.com/IvanBezrukavyi/ts-playwright/assets/23241358/968a2962-6bc5-472c-b95f-bc387ee3edc2">
## 8. Click on it and this navigation icon
<img width="1341" alt="image" src="https://github.com/IvanBezrukavyi/ts-playwright/assets/23241358/a769c3a4-a8a5-42b0-90d8-21cb294619cc">
## 9. Here we go!!! Now you can review the generated report.
Here is an example:
<img width="1723" alt="image" src="https://github.com/IvanBezrukavyi/ts-playwright/assets/23241358/42a3fc99-7692-4469-aa2c-efdac7d86c11">




