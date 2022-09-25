# Screens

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

- Service choice dropdown, shows only enabled and connected services
- Search input, to search fields
- List of fields to choose from

### Data Fields Placement Panel

- x and y-axis input
- series input
- filter input
- sort input

### Final Chart Preview

- two tabs, chart or table
- chart tab should show the chart (chart title, chart axis titles, legend, etc.)
- table tab should show a table with the same data used to populate the chart

### Bar Styling

- chart type dropdown (lets user choose between different chart types
- chart colors
- series type
- tooltip options (what the user sees when they hover over the chart/table)