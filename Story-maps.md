Story maps are a simple yet powerful tool to inform, engage, and inspire your audience with any story you may want to tell. Story maps are an effective way to harness the power of maps and geo-spatial visualization, bring data to life and make stories often hidden in data accessible to both the wider public or to a targeted audience including policy makers.

A story map is a combination of a narrative, photos, and videos with interactive maps. The MapX story map engine allows publishers of the platform to independently build story maps without any GIS or programming skills. Story maps can cover a wide variety of subjects and tell any type of story.

This chapter aims to provide MapX users with technical guidance on how to build a successful story map that is both interesting and informative. Furthermore, it includes the step-by-step procedure to build a story map.


## Tips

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

