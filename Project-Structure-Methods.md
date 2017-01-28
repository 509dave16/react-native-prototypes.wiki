#Project Structure Methods
- **FTF**(File Type First)(aka Directory Per Concept) - for the types(or concepts) of files that make sense in your application you make a folder for each(aka `reducers` folder)
  - Pros: Great a for a small application that is considered one feature. Such as a package like `body-parser`
  - Cons: Does not hold up in an application where there are many features. You wouldn't want to mix the `components`, `actions`, `reducers`, and `styles` of different features all together. **HOW ConFUsinG!!!**
- **Pods**(aka Feature First) - this is like the evolution of FTF by having file type folders for each feature. So the `authentication` feature would have the `components`, `actions`, `reducers`, and `styles` folders just like the `profile` feature would. Yaay for consistency! Hurrah!! We aren't confused about what's what anymore!!!
  - Pros: Look at `note 1` [here](#notes)
  - Cons: Look at `note 1` [here](#notes)
- **File Per Concept** - Even smaller than a FTF. This not for a feature. You are literally testing some minute operation very quickly in this case. Or attempting to demonstrate a very small concept. To compare to FTF you would literally have `actions.js`, `component.js`, `styles.js`, and `reducer.js`.
  - Pros: Look at `note 2` [here](#notes)
- **Directory Per Component** - this is a slight alteration to FTF. Essentially for the file type `component` you have separate directories for each component file. This is so that you can group the `styles` and `specs` for a component in one place. You could have `actions`, `routes`, `reducers`, and other file types in the component folder if it makes sense.
  - Pros: Look at `note 2` [here](#notes)
- **Directory Per View** - this is similar to Directory Per Component. We now have a `Routes` directory in our `components` directory. And there is now a `views` directory at the top level. I think a view is suppose to be considered like pages in your app that you navigate between. **NOTE**: might be a nice distinction in terms of knowing where all the pages(views) exist vs the widgets/pieces(components).
  - Pros: Look at `note 2` [here](#notes)
- **Alexis Mangin Concept(p.s. need a better name for this)** - this is like a more generic form of Pods. Pods is about Features, whereas AMC is more about how to rules for composing entities of a concept. And how the different concepts are able to access each other.
  - Pros: Look at `note 3` [here](#notes)

#notes
1. Refer to [this](http://engineering.kapost.com/2016/01/organizing-large-react-applications/) article for exposition on FTF and Pods.
2. Refer to [this](http://survivejs.com/react/advanced-techniques/structuring-react-projects/) article for exposition on File Per Concept, Directory Per Concept, Directory Per Component, and Directory Per View
3. Refer to [this](https://medium.com/@alexmngn/how-to-better-organize-your-react-applications-2fd3ea1920f1#.1qhp3xbbv) article for exposition on the Alexis Mangin Concept(**p.s. need a better name for this**)