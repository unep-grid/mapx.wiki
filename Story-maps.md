Story maps are a simple yet powerful tool to inform, engage, and inspire your audience with any story you may want to tell. Story maps are an effective way to harness the power of maps and geo-spatial visualization, bring data to life and make stories often hidden in data accessible to both the wider public or to a targeted audience including policy makers.

A story map is a combination of a narrative, photos, and videos with interactive maps. The MapX story map engine allows publishers of the platform to independently build story maps without any GIS or programming skills. Story maps can cover a wide variety of subjects and tell any type of story.

This chapter aims to provide MapX users with technical guidance on how to build a successful story map that is both interesting and informative. Furthermore, it includes the step-by-step procedure to build a story map.

## How to tell a great story?

A great story map is visually appealing, simple, focused, and flows both seamlessly and logically.

### A simple and targeted narrative

First, think about your audience. Before you build your story map, think about who you want to reach, what you want your key messages to be, and how the audience may find it meaningful. Do you want to raise awareness, be informative or catalyze action? Craft your text, maps, and other content to suit your audience and your objectives. Avoid jargon and acronyms that might be confusing to viewers unfamiliar with the topic of your story.

Next, think about your text, including the title and subtitles. It should be simple, clear, and compelling. The more you focus on essential elements, the more likely you are to tell an effective story. A person should not have to get to the fifth or sixth section in your story to understand its concepts and objectives.

In any medium, a good story typically has:
* Characters (i.e., a human face)
* A challenge to be faced
* Action
* A turning point when change happens
* A resolution

### Prepare your story narrative

To prepare your story map, you will need to:
* Identify and collect the base layers of data required to tell your story
* Collect any supporting media (i.e., photographs)
* Interview relevant people
* Know the problem
* Be able to contextualize the problem
* Know affected populations or beneficiaries of a project
* Identify people who provided technical assistance
* Identify challenges and outcomes
* Know the timelines involved in your story

We recommend creating what is known as a storyboard to plan your story map before developing it on the platform. With each step you should know what the content will include: a title, text, picture, video, and/or spatial data. You should then make sure the data is available within MapX. An example of a storyboard is available here and its implementation in MapX here.

### Easy-to-read maps

Make sure your maps are as simple, clear, and user-friendly as possible while incorporating cartography that matches your project. Edit your map to eliminate unnecessary details.

Choose an appropriate base map; for example, in many cases, a simple grey background map might be better suited than satellite imagery with too many details. Think about what custom pop-ups, legends, and symbols you want to provide to deliver your map's message.

### Multimedia content

Media should also be optimized for web use. Make sure your image sizes are appropriate for use in your story map. For instance, using a 10MB photo is never a good idea in a web app. We recommend using photos with a size less than 1MB.

Also remember to test your story map on different screen sizes and different devices (computer, tablet, smartphone): what looks great on one screen doesn't necessarily look great on another. This is particularly true between computer screens and mobile phones.

### Recommendations for story map development

* Develop story maps with 15 to 20 steps.
* Craft your title to be intriguing and descriptive.
* Begin with an introductory paragraph that summarizes the story and its conclusion. Try to include basic answers to the questions of ‘why, who, what, when, where.’ The reader should have a good idea of what took place after reading this paragraph.
* Provide more details in the following paragraphs, elaborating on the brief information in the first paragraph.
* Catch the audience's interest: use maps, images, key figures etc.
* Make your titles and subtitles active, engaging, and concise.
* Personalize your story: add pictures, citations, interviews, videos etc. 
* Give proper citation to maps, quotes and media used in the story map.
* Write short paragraphs – try to keep them under 100 words.
* Adapt the amount of text depending on its end-use: more text would be fine for online reading where less text would be appropriate if you plan to use this as a presentation.
* Give a voice to your story: call to action at the end of your story map if necessary
* Add a last step containing credits, contacts, organization logos, and if necessary, links to relevant external resources.


## Tips & tricks

### List of current shortcuts

* `space` Start / Stop autoplay
* `esc` Stop playing and close
* `l` Lock / Unlock story to interact with map features
* `← ↑ → ↓` Next / previous step. Continuous keypress will fast-forward the steps
* `0-9` Activate step number. Type without pause to reach a number greater than "9". For example, type `1` then `3` to activate step 13. There is no key repeat prevention: if you keep pressing `1`, it will try to reach step `11111111` : the last step will be played.

Note: Shortcuts only work in edit mode if the focus is on the map and the text editor is not active.

### Opening hyperlinks in new tabs

1. from the story map code:

    Use `target="_blank"`
    ```html 
    <a href="https://www.mapx.org" target="_blank">Link</a>
    ```

    [More info here ...](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Creating_hyperlinks)

2. from the editor:

    From the editor, you can achieve this by clicking on the "external" icon :
    <img width="717" alt="Screenshot 2019-06-13 at 12 11 07" src="https://user-images.githubusercontent.com/1196833/59424553-78c0df80-8dd4-11e9-9e66-169b1a1dc664.png">

### How to handle badly formatted HTML from story map slides ?

#### Description of a possible issue

- When the visual editor is launched , a cog logo appears and the editor toolbar does not show up.
- An error is visible in the console:
    ```js
    Error: Transition is undefined: ...
    ```
- Other "it does not work after I've made a manual operation" errors.

#### Probable cause

Badly formatted HTML in a slide

#### How to avoid it

Use the visual editor and don't modify HTML manually.

#### How to solve an issue

For large story map JSON, it could be difficult to detect errors simply by reading the code. A solution is to use a HTML validation tool, such as the one available in [jsfiddle.net](https://jsfiddle.net/).

MapX also has an integrated validator, but it's turned off at the moment. So, you will have to use an external tool for now.

1. Copy the JSON code from the story map editor
2. Open a javascript console
3. Paste the JSON in a variable. e.g. 
    ```js 
   var story={ "steps": []} 
   ```
4. Using a nested loop, extract the HTML for the desired language:
    ```js
    var txt = "";
    story.steps.forEach(
      function(s) {
        s.slides.forEach(function(sl) {
          txt = txt + sl.html.en
        })
      })
    ```
5. Copy the result. In Chrome interactive console, the command `copy(txt)` will copy the result in your clipboard.
6. Paste the result in [jsfiddle.net](https://jsfiddle.net/), under the HTML section
7. Now you can see issues visually. E.g. 

    ![image](https://user-images.githubusercontent.com/1196833/38861742-92971480-4233-11e8-927b-d75c61aa8c69.png)

