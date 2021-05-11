Done for the Masters Degree in Software Engineering, at Faculdade da Engenharia da Universidade do Porto. Software Evolution and Program Comprehension Course.

# **Download via Queue**

The issue ( which can be found at [https://github.com/nukeop/nuclear/issues/480](https://github.com/nukeop/nuclear/issues/480) ) Download song via Queue, is meant to provide a way in which a user can download a song currently selected in a queue , through the UI main context menu.
Although it is possible to download a song via the queue it takes a couple of clicks more when compared to this approach.

# **Requirements**

The issue at hand is supposed to prevent an excessive amount of clicks, when a user pretends to download a song. As it is possible to see, in the figure below, the current implementation,
though functional, requires the user to go around in a lot of places, in order to get to download a song via the queue.

![CES_2](https://user-images.githubusercontent.com/37588410/117600108-3da3c400-b143-11eb-85bf-44dc47f6ac9d.jpg)

The suggested fix, observable in the figure below, will have an options bar placed strategically in the queue so that the user as soon as a song is selected, will be able to download it, in just 
one additional click, and without having to open up another menu for it. The fix also provides another approach for queue management, as it adds options for adding the song to the favorites, or adding it to a playlist, though this is only graphical,
as there is no logic implemented for these two options.

![CES_3](https://user-images.githubusercontent.com/37588410/117600146-51e7c100-b143-11eb-9318-ddc65ba8a246.jpg)

The requirement listing is:

As a user I want to download the selected song in the queue so I can have an easy and quick way to store my favorite songs in local storage.

# **Design Of The Fix**

To design the fix, it was necessary to understand how the previous flow of the download feature was done. Given that it was only possible to download a song via the more button available
in the header of the queue, it was necessary to come up with a component that could provide a direct access to queue management options, that would fit the rest of the application, not only in
the aestethical way but also in how the functionality itself works. In that sense, it worked out, that the best place in which to place the options bar would be on the bottom of the queue. This
way, it would be possible to download a song in a single click without having to perform a lot of actions. The bar should follow the queue whenever needed, for example, when many songs are in the 
queue, which allows for a better navigation. 

Given this first conclusion, it was necessary to understand in which component should the bottom bar be coded. This is important in React given how ubiquitous concepts such as, parent component
, child component, props and state are. So for example, even though in theory, the bottom bar could have been placed in many spots of the application, in code terms, it simply cannot be. Since
we need to have information specific to the Queue, namely, songs that are in it and the song that is currently selected, the created component has to be a descendant of a component that is responsible
for storing that information and capable of passing it down to said descendants. Therefore the only component that could fit the description was the PlayQueue component, responsible precisely for the handling and rendering
of the components that compose the queue itself. It also defines logic for actions, such as, changing selected track, adding tracks to the queue, switching order of tracks, etc...

The QueueBottomBar component that resulted from the process, is a direct child of the PlayQueue and receives from the parent, as props, the songs that are present in the queue, the index of the currently selected song in the queue,
and the function that will be called to start the download process. As it is possible to see in the figure below of the class diagram, this fix provides a more direct way of handling the download process, since the other component 
where there is download related logic is the QueueMenuMore, that is not a direct descendant of the PlayQueue component.

![CES Class Diagram](https://user-images.githubusercontent.com/37588410/117600237-7ba0e800-b143-11eb-95f5-621aa7a68b40.jpg)

The first sequence diagram, presented in this sequence of figures, presents the flow of the previously implemented download logic, while the second one presents the suggested fix flow.

![CES Sequence Diagram 2](https://user-images.githubusercontent.com/37588410/117600330-a0955b00-b143-11eb-95d9-56b2a6093d2f.jpg)

![CES Sequence Diagram](https://user-images.githubusercontent.com/37588410/117600283-907d7b80-b143-11eb-8214-280e0a9337b0.jpg)

# **Source Files Modified**

* nuclear\packages\app\app\components\PlayQueue\index.js - The parent component, AKA, the component that represents the Play Queue where songs are presented.

* nuclear\packages\app\app\components\PlayQueue\QueueBottomBar\index.js - The child component, AKA, the component that will represent the Bottom Bar placed in the Queue, with which the user will 
interact.

* nuclear\packages\app\app\components\PlayQueue\QueueBottomBar\styles.scss - The scss file, where the styling of the QueueBottomBar is defined.

# **Source of the Fix**

Since the project uses Electron, the components are developed using the React language. For the PlayQueue\index.js file (Parent Component) only one change is performed:

![ces_1](https://user-images.githubusercontent.com/37588410/117600525-fff36b00-b143-11eb-98f1-23c9c655a4f8.jpg)

<QueueBottomBar addToDownloads={this.onAddToDownloads}
                  items={items}
                  currentSong={currentSong} />

The QueueBottomBar component with the suggested fix is called and two variables and one function are passed as props to it. The two variables, items and current song, represent the array of 
songs AKA the queue and the index of the song currently selected in the queue respectively, while the addToDownloads function will successfully begin the download process:

```
onAddToDownloads = (track) => {
    const { actions, plugins, settings, t } = this.props;
    const { addToDownloads, info } = actions;
    const clonedTrack = safeAddUuid(track);
    const artistName = _.isString(_.get(track, 'artist'))
      ? _.get(track, 'artist')
      : _.get(track, 'artist.name');
    addToDownloads(plugins.plugins.streamProviders, clonedTrack);
    info(
      t('download-toast-title'),
      t('download-toast-content', { artist: artistName, title: track.name }),
      <img src={track.thumbnail} />,
      settings
    );
  };
```
This function was already developed, therefore it only needed to be reused in the suggested fix. 

For the QueueBottomBar\index.js file:

```
export const QueueBottomBar= ({
  addToDownloads,
  items,
  currentSong
}) => {

  const handleDownloads = () => {
    if ((currentSong !== null && currentSong >= 0) && (items !== null && items !== undefined && items.length > 0)) {
      addToDownloads(_.get(items, currentSong));
    }
  };

  const bottomBarOptions = [{
    link: '#',
    iconName: 'triangle left',
    onClickHandler: null
  },
  {
    link: '#',
    iconName: 'star',
    onClickHandler: null
  }, 
  {
    link: '#',
    iconName: 'download',
    onClickHandler: handleDownloads
  }];
```
Here we can see the definition of the component itself, and how the props passed from the parent component are received. It is also possible to see the handleDownloads function, that will verify if
there is a valid selected currentSong and if there are songs in the Queue, which in case both these conditions are true, will call the addToDownloads method defined in the parent component (PlayQueue), passing the selected track.
The song is then downloaded. The bottomBarOptions variable, represents an array of objects with the options available in the QueueBottom bar, which are the Add To Playlist, Add To Favorites, and of course Download Track options.
For each option, there is a link available, though it serves only for aesthetic purposes, an icon name, which will help display the correct icon to the user, and the onClickHandler, which defines the function to be executed, when the corresponding
icon is clicked. As previously explained, there is only logic for handling downloads, given that the issue only mentioned the download part.
```
return (
    <div className={styles.queue_bottom_bar}>
      Current Track
      <hr/>
      <ul className={styles.bottom_options_container}>
        {bottomBarOptions.map((item, index) => {
          return (
            <li className={styles.bottom_option_item} key={index}>
              <a href={item.link} onClick={item.onClickHandler} draggable='false'>
                <Icon size='large' name={item.iconName}/>
              </a>
            </li>
          );
        })}
      </ul>
    </div>
```
Here the HTML that will be rendered is presented. It consists of a main div, that will be placed on the bottom of the Queue and in it, will be an unordered list element enclosed, in which
the options will be presented. The array of options previously created is then mapped, for better abstractability/modularity, and for each option, a list item is rendered, using the information
stored in the each of the object.
```
QueueBottomBar.propTypes = {
  addToDownloads: PropTypes.func,
  items: PropTypes.array,
  currentSong: PropTypes.number
};

QueueBottomBar.defaultProps = {
  addToDownloads: () => {},
  items: [],
  currentSong: 0
};

export default QueueBottomBar;
```
Finally, the last part of the file consists of using React based functions, such as propTypes, which help define what should be the variable types of the props that are passed to the component,
and the defaultProps function, that will give a default value to the props in case this value isn't defined in the parent component. The component is also exported for use in the rest of the system.

The styling code is presented (file PlayQueue\QueueBottomBar\styles.scss) just so it is better understood how the fix was approached graphically:
```
@import '../../../vars';

  .queue_bottom_bar {
    position: sticky;
    top: 90%;
    font-size: 120%;
    font-variant: all-small-caps;
    background-color: $background;
    box-shadow: -5px 0px 5px 0px rgba(0, 0, 0, 0.18),
    -5px 0px 20px 0px rgba(0, 0, 0, 0.09);
  }

  .bottom_options_container {
    display: flex;
    align-items: center; 
    justify-content: center;
  }

  .bottom_option_item {
    display: inline-block;
    padding-right: 20%;
  }
```

# **Result Image**

![CES_4](https://user-images.githubusercontent.com/37588410/117600887-c4a56c00-b144-11eb-9f90-c6e48588b789.jpg)

# **Submit the Fix**

* **Edit 1**. A pull was submitted on the project's GitHub, and at the time of the writing of the document, it still
hasn't been merged, since after performing a rebase of the changes to the local branch, there is an external library problem, preventing the program to start execution in the local workplace. 
* **Edit 2**. This probably happened during the rebasing procedure. In order to prevent, wrongful merging a WIP flag has been added to the title, due to the fact that I will have to deliver my monograph alongside delivering 3 submissions for different courses until the end of May, which doesn't leave me with a lot of time to verify what was the change that broke my local workplace.
* **Edit 3**. Given that I don't have much time to spend on verifying the origin of the error, I suggested that the PR should be closed, so that one day when I'm more available, I could open a new one, where the proposed changes where included (that consisted mainly of changing the BottomQueueBar index.js file to a TypeScript File) and hopefully at that time no errors will occur, and the PR will be merged.

**The pull request is found at [https://github.com/nukeop/nuclear/pull/936](https://github.com/nukeop/nuclear/pull/936)**


**Proof of error existence at running the npm start**

![image](https://user-images.githubusercontent.com/37588410/117750928-2b418d00-b20c-11eb-8c44-456714a54cdd.png)
