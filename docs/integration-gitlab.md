# Gitlab <a href="https://faradaysec.com/pricing/"><p class="professional">PROFESSIONAL</p></a> <a href="https://faradaysec.com/pricing/"><p class="corporate">CORPORATE</p></a>

**This feature is only available for our [Professional and Corporate](https://www.faradaysec.com/#download) versions.**

This is a feature that allows you to send vulnerabilities from Faraday to GitLab.

## Initial Configuration

### GitLab's Configuration

Login into [GitLab](https://gitlab.com/) and navigate to Settings > [Access Tokens](https://gitlab.com/-/profile/personal_access_tokens)

![](/images/integrations/gitlab/gitlab-settings.png)

![](/images/integrations/gitlab/gitlab-access-tokens.png)

Create a Personal Access Token with the API Scope active:

![](/images/integrations/gitlab/gitlab-access-api.png)

![](/images/integrations/gitlab/api-created.png)

**Copy and keep your generated personal access token**

Now, select a [Project](https://gitlab.com/dashboard/projects) from GitLab to connect with Faraday

![](/images/integrations/gitlab/gitlab-projects.png)

****

### Faraday's Configuration

Login into Faraday's Web UI and go to Setting clicking on your username at the top-rigth corner:

![](/images/integrations/Settings.png)

Inside Settings, navigate to Ticketing Tools and Select GitLab from the dropdown menu:

![](/images/integrations/gitlab/ticketing-tools-gitlab.png)

Now, complete those fields with your GitLab Project information. 

**Access Token** (example): 4WRurWXnftGRbqCbJVUG

**Project** (example): TEST-PROJECT

**template** : choose a template from the dropdown menu (templates should be inside Faraday's Server at `/home/faraday/.faraday/integrations_templates/`)

Click [here]() to download an example template.

If everything is Ok, click on the green Save button and you should see a pop-up like this:

![](/images/integrations/faraday-succeed.png)

****

## Send vulnerability to GitLab

Access your Faraday's Web UI and go to Manage > Vulns.

![](/images/integrations/without-tracker.png)

Click on the dropdown menu **Add columns** and add the **issuetracker column**.

![](/images/integrations/add-column.png)

![](/images/integrations/with-tracker.png)

Now, select the vulnerability you want to export and click on **Tools** > **Gitlab**

![](/images/integrations/gitlab/tools-gitlab.png)

![](/images/integrations/gitlab/send-to-gitlab.png)

Click Ok.

You should see the word **Gitlab** appearing on the issuetracker column at your vuln, you can click on it to see the issue that has been created on gitlab!

![](/images/integrations/gitlab/gitlab-issue.png)
