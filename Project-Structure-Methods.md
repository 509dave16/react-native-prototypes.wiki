#Project Structure Methods
- **FTF**(File Type First) - for the types of files that make sense in your application you make a folder for each(aka `reducers` folder) [](http://engineering.kapost.com/2016/01/organizing-large-react-applications/)
  - Pros: Great a for a small application that is considered one feature. Such as a package like `body-parser`
  - Cons: Does not hold up in an application where there are many features. You wouldn't want to mix the `components`, `actions`, `reducers`, and `styles` of different features all together. **HOW ConFUsinG!!!**
- **Pods**(aka Feature First) - this is like the evolution of FTF by having file type folders for each feature. So the `authentication` feature would have the `components`, `actions`, `reducers`, and `styles` folders just like the `profile` feature would. Yaay for consistency! Hurrah!! We aren't confused about what's what anymore!!!

**NOTE**: Refer to [this](http://engineering.kapost.com/2016/01/organizing-large-react-applications/) article for exposition on FTF and Pods.