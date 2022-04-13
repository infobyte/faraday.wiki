<a name="index"></a>
### Index **(V3 Deprecated)**
* [How to create Custom Fields](#cf_creation)

### Intro
Custom Fields allow you to extend the vulnerability's model with more fields. Custom fields type can be **int**, **str** and **list**.

With our [Professional and Corporate](https://faradaysec.com/pricing/) versions, you can use the Custom Fields in the [Executive Report](./Report.md).

If you want to learn more about the usage of Custom Fields through Faraday's API, follow this [link](./Using-custom-fields-from-the-API.md).

<a name="cf_creation"></a>
## How to create Custom Fields

### From Web UI

You can create/edit/delete a Custom Field from [Settings](./Settings.md). Let's create one as an example:

![](./images/custom_fields/custom_field_new.png)

* You must fill the following fields in order to create a Custom Field:
    * _Display name_: the display name that you will see on the vulnerability form.
    * _Name_: the name of the field (must be unique).
    * _Type_: data type of the field, it can be: **int**, **str** or **list**.

       ![](./images/custom_fields/custom_field_creating.png)

* Once you create a Custom Field, you will see it listed as below:

  ![](./images/custom_fields/custom_field_list.png)

* After successfully creating the custom field, you will see it on the vulneraibity form:

  ![](./images/custom_fields/custom_field_in_vuln_form.png)

### From Terminal
**Step 1:** Add custom field

```
$ faraday-manage add-custom-field 
```

**Step 2:** After the command execution, you will be prompted by a wizard where you must input the following information:

* _Field name_: the name of the field.
* _Display name_: the display name that you will see on the vulnerability form.
* _Type_: data type of the field, it can be: **int**, **str** or **list**.
* _Order_: the order shown on the vulnerability form.

The following example will add the CVSS field to the vulnerability model:

```
This wizard will guide you to ADD custom field to the vulneraiblity model.
Field name: cvss
Display name: CVSS
Field type (int, str, list) (int, str, list): str
Field order index: 0
New CustomField will be added to vulnerability -> Order 0 (cvss,CVSS,str) <-, confirm to continue (yes/no): yes
```

**Step 3:** After successfully creating the custom field, you will see it on the vulneraibity form:

![Vulnerability custom fields](./images/custom_fields/vulnerability_custom_field.png)