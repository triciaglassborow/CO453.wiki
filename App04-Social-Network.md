#  Documentation

***
## Features
1. Adding Message Post
1. Adding Photo Post
1. Viewing Feed
1. Viewing All Posts By Username
1. Adding Comment
1. Removing Post
1. Liking Posts
1. Un-liking Posts

## Case diagram
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Case%20Diagram.png)
## Class Diagram
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Class%20Diagram.png)

# Testing

***

## Adding Message Post
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Message%20Post.png)
## Adding Photo Post
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Photo%20Post.png)
## Display Feed
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20View%20Feed%201.png)
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20View%20Feed%202.png)
## Display By Username
 ![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20View%20By%20Username.png)
## Add Comment
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Add%20Comment%201.png)
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Add%20Comment%202.png)
## Remove Post
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Remove%20Post%201.png)
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Remove%20Post%202.png)
## Like Post
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Like%20Post%201.png)
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Like%20Post%202.png)
## Unlike Post
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Unlike%20Post%201.png)
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/App04%20Unlike%20Post%202.png)
## Black Box Testing
| Test | Data Entered | Expected Result | Actual Result | Comments |
| ---- | ---- | ---- | ---- | ---- |
| invalid selection input | 9 | error Message & repeat | terminal closes | incorrect
| invalid selection input | y | error Message & repeat | terminal closes | incorrect
| valid selection input  | 1 | message post | message post | correct
| valid selection input  | 2 | photo post | photo post | correct
| valid selection input  | 3 | view feed | view feed | correct
| valid selection input  | 4 | display by username | display by username | correct
| valid selection input  | 5 | add comment | add comment | correct
| valid selection input  | 6 | remove post | remove post | correct
| valid selection input  | 7 | like post | like post | correct
| valid selection input  | 8 | unlike post | unlike post | correct
| message input | hello | message post "hello" | message post "hello"| correct
| photo input | pic.png | photo post "[pic.png]" | photo post "[pic.png]" | correct
| valid username search input | Tricia (a username) | Tricia's posts displayed | Tricia's posts displayed | correct
| invalid username search input | abc (not a username) | nothing displayed, back to selection | nothing displayed, back to selection | correct
| valid comment input | 3 | Comment added to post | Comment added to post | correct
| invalid comment input | 10 | Comment not added, back to selection | terminal closes | incorrect
| valid remove post input | 3 | post removed | post removed | correct
| invalid comment input | 10 | no post removed, back to selection | terminal closes | incorrect
| valid like post input | 3 | post liked | post liked | correct
| invalid like  input | 10 | no post liked, back to selection | terminal closes | incorrect
| valid unlike post input | 3 | like removed | like removed | correct
| invalid comment input | 10 | no like removed, back to selection | terminal closes | incorrect


# Evaluation

***

* no error check for selection, add comment, remove post, like and unlike.
* no inheritance, a bit of code duplication.
* posts get deleted after the terminal closes, they're not saved anywhere permanently
* no unit testing 