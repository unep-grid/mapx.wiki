Administrators are in charge within a project of managing user roles as well as configuring its settings (e.g. title, abstract, countries highlighting, map projection, default map position). They are also responsible for establishing a work strategy within the project and verifying the content that has been published.

Tools for managing projects and users are described in the following sections.

## Data catalog organization

Administrators can define the default organization of the data catalog in their project. This includes sorting of views and grouping in categories and subcategories (detailed explanations [here](https://github.com/unep-grid/mapx/wiki/MapX-user-interface#sorting-views)). To do so, administrators must first organize the data catalog as they wish and then save its state using the **Save views list state** tool available in the **Toolbox**. Thus, users connecting to the project will see the organization as thought by the administrators but will still have the possibility of modifying it for their personal session in MapX (see [§2.1.5](https://github.com/unep-grid/mapx/wiki/MapX-user-interface#sorting-views)).

## Project configuration

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/becc9ee9-2f96-4aa0-9367-60f785105269" width=500>
  <br>
</p>

Administrators can access the **Project configuration** tool from the **Toolbox** and fill/update the following settings:

- **Title** (multilingual)
- **Description** (multilingual): brief summary of the project content
- **Initial map position**: default map position when the project is loaded by a user. In addition, it is possible to limit the map panning to the defined position, thus limiting what users will be able to see when exploring the project (e.g., a project can be limited to the Mediterranean region and only display its extent).
- **Countries to be highlighted on the map**
- **Default theme**: default MapX theme when the project is loaded by a user
- **Alias of the project**: a human readable name with which the project is identified and that can be used in the URL for accessing the project
- **Enable globe mode**: administrators have the option to default to the globe mode to display data in the map instead of the Web Mercator projection. ⚠ Enabling the **Use extent to limit map panning** setting (in the **Initial map position** section) will automatically disable the globe mode.

In addition to the settings above, there are two options for defining the degree of openness of the project:

1. Public or private project: while public projects can be searched in the list of projects by all MapX users, private projects are only visible/accessible by their members. ⚠ Don't forget that it is possible to define specific reading rights for each view of a project. It is therefore possible to publish private views (e.g. available only to members) in a public project.
2. Allow public users to apply for a member role in the project: this option complements the **Invite a new member** tool available to administrators (see below).

## Management of members/roles

⚠ Within a project, each time a member is added or user roles are updated, all project administrators will receive an email notifying them of these changes.

### Invite new members

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/198289215-0f27cfd0-13b0-4442-8567-6facef7cc301.png" width=450>
  <br>
</p>

Administrators can invite users to join their project from the **Invite a new member** tool available in the **Toolbox**. To do so, the email address of the person to add must be entered in the panel and one of the following option should be selected:

1. **Invite**: A formal invitation is sent to the person by email. The invitation must be accepted within two days by clicking on the link provided in the email.
2. **Add**: The person is directly added to the project as a member. They are notified by email about their new membership. ⚠ For this option to be available, the email address provided must be that of a user who is already registered in MapX.

### Setting users roles and permissions

<p align="center">
  <img src="https://user-images.githubusercontent.com/19908801/198291204-6cadf911-0ff7-40c1-869a-45cbda140c19.png" width=350>
  <br>
</p>

Administrators can define the roles of each project member from the **Define Roles** tool. Please note that users must first be added as members before being able to upgrade their role. The different types of roles available in MapX are described in section 1.2 [MapX key concepts](https://github.com/unep-grid/mapx/wiki/Introduction#roles).

Only administrators can define the roles of other members, publishers, and administrators. If more administrators exist, each of them oversees the management of the project and has equal full power. An administrator must be designated as **Contact person** to receive membership requests that are sent by public users - if the service has been enabled in the project configuration.

### Receiving/accepting membership requests from public users

Requests from public users wanting to become members of a project are sent by email to the project **Contact person** (see above). These emails, sent from <bot@mapx.org>, contain all the necessary information for the **Contact person** to accept or refuse the requests. To accept, the administrator simply has to click within two days on the link provided in the request. An invitation will be sent back to the user that requested the membership.
