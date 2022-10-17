# Key Requirements
- The system shall allow an end user to connect to third party APIs to request data.
- The system shall secure end users' data from unauthorized access.
- The system shall allow users to create graphs and tables using requested data from APIs.
- The system shall contain customized dashboards showing key information to the end user.

# UI Layout Requirements

## Login Screen
- The system shall present the user with fields to enter their e-mail and password.

## Create Account Screen
- The system shall present the user with fields to create an account.

Fields desired:
- First name, last name
- Email
- Create Password, Confirm password

## App Home Screen
- The system shall present the user with the home screen upon authentication.
- The home screen shall present the user with a custom dashboard on the home screen.
- The custom dashboard shall present the user with graphs from different services.
- The custom dashboard shall present the user with tables from different services.
- The home screen shall have tabs or buttons to switch between dashboard views.
- The custom dashboard should be in the centre of the home screen.

## Nav Bar

## Services
- The system shall present the user with a list of services that they can connect to.
- The system shall present the user with a list of services that they are connected to.
- The system shall present a call to action informing the user to enable services if they are not connected to any.

#### Service button/panel
 - The services page shall have a name and logo representing each individual service.
 - The services page shall have a settings icon which leads to the settings page.
 - A service shall have an on/off switch to toggle connection to the service.

### Charts

- Each chart on the dashboard should be its own component.
- A chart shall be in the form of a Pie chart, Line chart, Bar graphs, scatter plots, or tables.
- A Chart should be resizable.
- When double-clicking on a chart, the system should take the user to the Create/Edit Chart screen

## Create/Edit Chart Screen

- The system shall have four steps to create a new chart.
- The first step shall prompt the user to select which data fields shall be plotted.
- The second step shall prompt the user to specify how the data should be visualized.
- The third step shall prompt the user to modify the styling choices on their data visualization.
- The fourth step shall showcase the user a preview of how they can expect the data to be visualized.

### Data Fields Panel
- The system shall showcase a list of all available data fields that the user can select.
- The system shall only show enabled or connected services.
- The system shall showcase available data fields in the form of a dropdown menu.
- The system shall have a search input to search available data fields.

### Data Fields Placement Panel

- The system shall request the user to specify how they want their data to be represented.
- The system shall ask the user the type of graph that they would like to showcase their data in.
- The system should ask which data belongs in the x or y axis.
- The system should ask the user to group data in series.

### Bar Styling
- The system shall present the user with options to change the chart colour.
- The system shall request the user to add titles and labels.

### Final Chart Preview

- The system should have two views, wherein the data is showcased in table form, as well as chart form if applicable.