# Jira <a href="https://faradaysec.com/pricing/"><p class="professional">PROFESSIONAL</p></a> <a href="https://faradaysec.com/pricing/"><p class="corporate">CORPORATE</p></a>

**This feature is only available for our [Professional and Corporate](https://www.faradaysec.com/#download) versions.**

This is a feature that allows you to send vulnerabilities from Faraday to JIRA.


## JIRA's Configuration

##### 1. Follow the instructions based on you JIRA Instance (On-prem or Cloud)

=== "JIRA Software"

    Copy your instance URL and Project Key from your JIRA instance information:

    ![](/images/integrations/jira/jira-software-projects.png)

    **URL** (example): https://localhost:8080/

    **Project Key** (example): FARADAYPRO

    **template** : choose a template from the dropdown menu (templates should be inside Faraday's Server at `/home/faraday/.faraday/integrations_templates/`)

    Click [here]() to download an example template.

=== "JIRA Cloud"

    Copy your JIRA Instance URL and Project Key information:

    ![](/images/integrations/jira/Jira-Projects.png)

    **URL** (example): https://example.atlassian.net/

    **Project Key** (example): FARADAYPRO

    **template** : choose a template from the dropdown menu (templates should be inside Faraday's Server at `/home/faraday/.faraday/integrations_templates/`)

    Click [here]() to download an example template.

    Now, we need to **activate OAuth Authentication**:
    
    Inside your JIRA Cloud click on the gear icon at the top-right corner (left side of your profile icon) and click on **Products**, then, on the left-side bar, click on **Application links**

    ![](/images/integrations/jira/products-jira.png)

    ![](/images/integrations/jira/application-links-jira.png)

    On the input bar at JIRA, enter your Faraday's URL (example: http://localhost:5985)

    !!! info ""
        If this message appears and the URL is correct, just click Continue

        ![](/images/integrations/jira/jira-application-error.png)

    Fill the application fields, in this case, Faraday as the Application Name, you **must** select the option **Generic Application** as the **Application Type** and **Mark** the option **Create incoming link**. Then, click Continue.

    ![](/images/integrations/jira/application-fields-jira.png)
    
    Now, you will need to create a:
    
    -  **Consumer Key**: you should **copy and save this** for after configuration at Faraday.

    - **Consumer Name**: In this case, we use Faraday.

    - **Public Key**: To create this Public Key, you will need to execute the following command on your Faraday Server: **`faraday-manage generate-rsa-keys --integration jira`** you will receive something like this:
    
        ```
        -----BEGIN PUBLIC KEY-----
        9YxXl4D/aL/iE94MsUc9t3FFoNCP97Sfel7o+1q5YOF79qlKGbP3mXgbel/LUaSj
        Vd91dnpg1OS1PH0p6YMDsCQfXSVBpC2OUY2hDkEwPUT/OKeAq+XE5sqEqoUeDdrS
        OOWVuEYlWZl6ghS2TABFN5VXPgWg30Ne4L0nlDqJh2BD7RACa+Wpzbr2b/HmIxSf
        WOj6mu7eK7Vx38CyrnOci8u59Mv/IXsEppU6nGgMZ7/Hw1ojaeSn0W6wF0Wsk3EG
        RY/wYngdCYQEQx0rDnannBnP6EuYaqwBtNjcPpp9zvsZt+d1qmOWbii4rbqfY4BR
        n42R05zamkSNqbwdoQ1JDyv90D6lrG+JLq/BjHaIJlAhnDIWfX6DtqgUOD3VUQfC
        GQvvguRA
        -----END PUBLIC KEY-----
        ```
        Just **copy and paste it** inside your Publick Key field at JIRA.
    
    ![](/images/integrations/jira/link-applications-jira.png)
    
    Then, click Continue to generate the application.
    
    If everything is Ok, you should see this screen:
    
    ![](/images/integrations/jira/all-applications-jira.png)

****

!!! note ""
    Faraday authenticate to Jira using OAuth 1.0 A

##### 2. Generate RSA Keys

Run `faraday-manage generate-rsa-keys --integration jira` to generate the RSA key pair that Jira requests for the OAuth authentication process.

Create Application Link (using the public key generated).

When you’re creating the Application Link, it will ask you for a Public Key. You need to paste there the public key that the command in the section above printed.
Begin authentication
Once you’ve created the Application Link, go to Faraday’s Settings and select the Ticketing Tools section. Once there, select JIRA and you will see a section named OAuth Authentication. Here, all you need to do is to type the Consumer Key that you specified in the Application Link and click on the button next to the input field to begin the authentication process. The text right next to the button will show you the status of the process. If everything goes well, the status will be Authenticated.
Once you’ve been authenticated to Jira using OAuth1.0a, you’ll be able to send vulnerabilities to Jira without providing any credentials.
RSA Keys
Generate RSA keys: faraday-manage generate-rsa-keys --integration jira
Show current RSA keys: faraday-manage show-rsa-keys --integration jira
Remove current RSA keys: faraday-manage remove-rsa-keys --integration jira
​

**RSA Keys Commands**

```
Generate RSA keys: faraday-manage generate-rsa-keys --integration jira
Show current RSA keys: faraday-manage show-rsa-keys --integration jira
Remove current RSA keys: faraday-manage remove-rsa-keys --integration jira
```


## 3. Faraday's Configuration

Login into Faraday's Web UI and go to Setting clicking on your username at the top-rigth corner:

![](/images/integrations/Settings.png)

Inside Settings, navigate to Ticketing Tools and Select JIRA from the dropdown menu:

![](/images/integrations/jira/ticketing-tool-jira.png)

=== "JIRA Software"

    Paste your JIRA instance information and paste it on the correct fields.

    If everything is Ok, click on the green Save button and you should see a pop-up like this:

    ![](/images/integrations/faraday-succeed.png)

=== "JIRA Cloud"

    Inside the ticketing tool at Faraday, paste your instance URL and Project Key, then, add your **Consumer Key** into the OAuth Authentication field, after this, click the round button to authenticate!

    ![](/images/integrations/jira/authorize-faraday.png)

    You should see this, **click on Redirect to JIRA**, once on JIRA website, **click on Allow** and wait until receive an Access Approved message, once received, close the tab.

    ![](/images/integrations/jira/jira-website.png)

    ![](/images/integrations/jira/approved-message.png)

    Once in Faraday, click on Authorized.

    ![](/images/integrations/jira/aouth-succeed.png)

****

## 4. Send vulnerability to JIRA

Navigate to the Manage > Vulns view inside Faraday's Web UI

To send vulnerabilities to JIRA, select the desired vulnerabilities, click on the Tools button at the top-right corner and then click on JIRA.

![](/images/integrations/without-tracker.png)

Click on the dropdown menu **Add columns** and add the **issuetracker column**.

![](/images/integrations/add-column.png)

![](/images/integrations/with-tracker.png)

Now, select the vulnerability you want to export and click on **Tools** > **JIRA**

!!! info ""
    Keep in mind that only confirmed vulnerabilities can be sent.

![](/images/integrations/jira/tools-jira.png)

!!! info ""
    Once the JIRA dialog opens, you have two options:

    You can use the default data saved in the Ticketing Tools section of Settings (see Save JIRA's Configuration for more information):

    You can overwrite JIRA default data by clicking on the checkbox button and then manually input your JIRA credentials. Then click OK:

    If you overwrite only one field, Faraday will fill the others fields with the default data. E.g: if you overwrite Project Key, Faraday will fill URL field with the information you have saved in Settings.

![](/images/integrations/jira/send-to-jira.png)

Click Ok.

You should see the word **JIRA** appearing on the issuetracker column at your vuln, you can click on it to see the issue that has been created on JIRA!

![](/images/integrations/jira/vuln-with-jira.png)

![](/images/integrations/jira/jira-issue.png)

Template
The template's name where you'll define the issue's description. You can call any attribute of the vulnerability object using Jinja2 syntax. E.g., if you want your issue in JIRA to have as description the target, the hostnames, and the severity of the vulnerability, the template would be as follows:
```
Target: {{target}}
Hostnames:
{%for hostname in hostnames%}
    - {{hostname}}
{%endfor%}
Severity: {{severity}}
```

This template must be located inside the folder ```/home/faraday/.faraday/integrations_templates/```

You can also link an issue to an Epic. To do so, look after the custom field Epic Link of your instance and add it to your issue’s configuration (just as the example above). Once you add it, you need to type in the input field the issue keys of the epic.

[documentation]:https://confluence.atlassian.com/adminjiraserver/using-applinks-to-link-to-other-applications-938846918.html
