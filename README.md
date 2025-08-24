# Email Labeling Workflow

This workflow automates the process of labeling incoming emails in your Gmail account. It uses a text classifier to categorize emails and then applies the appropriate label.

## Workflow

The workflow is built using n8n and consists of the following steps:

1.  **Gmail Trigger**: The workflow is triggered when a new email is received in your Gmail account.
2.  **Text Classifier**: The email content is then passed to a text classifier, which is powered by a Google Gemini Chat Model. The classifier categorizes the email into one of the following categories:
    *   **3MTT**: Updates from the 3MTT program, announcements about assessments, project-related tasks.
    *   **AI code tools**: Tutorials on AI coding tools, discussions on integrating AI into workflows.
    *   **Importance**: Loan approval notifications, job interview schedules, urgent action requests.
    *   **Others**: Default category for uncategorized or general content.
    *   **Power Learn Project plp**: Updates from PLP, learning assignments, project collaboration.
3.  **Add Label**: Based on the category assigned by the text classifier, the workflow adds the corresponding label to the email in Gmail.

## Images

Here are some images related to the workflow:

### Email Classifier
![Email Classifier](email%20classifier.png)

### Email Labeling
![Email Labeling](Email%20labeling.png)

### Email
![Email](Email.png)

