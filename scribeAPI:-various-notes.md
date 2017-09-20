# The app/ folder

## assets folder

## javascripts
### admin
- stats.js.coffee - seems to make interactive analysis with charts from json data (/projects/stats.json)

### components
Uses coffee-react which is currently deprecated <https://github.com/jsdf/coffee-react>. It's a combination of react and coffescript. Here are some of the important files I noticed:
- login.cjsx - does all the high level construction of login options
- app-router.cjsx - routes all the main URLs to pages and renders html for each page
- app.cjsx - renders most high-level features: main header, footer, etc.

#### core-tools
More React classes to handle little details once you select marking/transcribing

#### mark/tools
These files handle creating, dragging, deleting rectangles/circles for marking.

#### transcribe
Basically, all the interaction you do with the transcribing part of UI is all handled in these cjsx files.

#### verify
Same for verifying UI.

### partials
This folder contains files that renders three sections of the webpage: footer, main header, zooniverse-logo

## stylesheets
Everything CSS in .styl files. This is where I fixed the radius/size of the marking circles.

***

# Where to go to edit the html files of the website:

### project/cc-ing/content

This is where you can edit the html files. These html files are connected to the stylesheets. 


## Update a specific area of a project:

For speed, one may wish to skip certain aspects of project load. To only update a specific area of a project, pass the optional AREA param to `project:load`:

```
  project:load[proj-name,AREA]
```

AREA can be any of the following:
* `content`: Update page content, help texts (excluding help text occurring inside workflow jsons), & tutorials
* `subjects`: Update groups, sets, subjects (without deleting anything)
* `workflows`: Update workflows & tasks

For example, to activate changes one has made to project title, description, or custom pages:
```
  project:load[proj-name,content]
```

To activate changes made to a Mark task (or anything else task related):
```
  project:load[proj-name,workflows]
```

After adding several new subjects csvs, to activate the new subjects (without deleting any existing):
```
  project:load[proj-name,subjects]
```