# Filing a bug
Users of the repository are free to file bugs and request enhancements by opening  in github issues and tagging as the appropriate  "type:" below.   The team will assign a priority and put it in its backlog.  The team also drives iterations by the 'types' that are scenarios and stories.   These show up in the Project associated with this repo.   The size of the stories are estimated using t-shirt sizing.  Here is a description of the labels used.   We use a label system influenced by this post on [sane github labels](https://medium.com/@dave_lunny/sane-github-labels-c5d2e6004b63)  Labels can be created using [git=label-cli](https://github.com/jasonbellamy/git-label-cli).  See [[Setting Up Labels|Setting Up Labels]] for more information.

# Labels and their meaning in this repository

Label prefix	 | Label Suffix  | Purpose / type of issue
-----------------|---------------|----------
**Type** | | **Indicates what kind of issue it is from a bug or doc issues to a scenario or story**
|  | Scenario | Scenarios are collections of stories that enable a user of the system to reach a goal.  They are usually associated with a particular 3 panel payoff storyboard
|   | Story | Each scenario will be broken down into stories.   A recorded story in the issues list, will reference (via #(Issue Number)) the scenario it is describing. If the story is broken down into sub stories, those sub stories will also be marked as a Story.   As the stories evolve, the issue will be edited to reflect it’s evolution.   Once the story is implemented, the story will be marked close; and the commit message for the source will reference the story number (e.g. “completed ‘showing arrow for currency trend’ ref #4”).  The story tag is combined with a “T-shirt” size and a priority based on your goals.
|  | Enhancement | A work item that supports a story; something that can be implemented to support the story to make it better; but that isn’t a “bug”.   When the enhancement is implemented, the commit message to the server indicates the issue; and the enhancement indicates what branch has been closed. (there by default in GitHub)
|  | Bug | A defect found in a particular story that needs to be fixed to mark it complete. (there by default in GitHub) 
|  | Doc | Information to go in the end user, wiki or code documentation
|  | Question | Questions for someone on the project or usage of a particular component
**Size** | | **Size is used as an estimate.  We use 't-shirt' sizes to indicate the relative effort needed for the Scenario** / Story / Enhancement or bug as needed by the team to manage backlog.
| | S | e.g. Size:S Small Size
| | M | e.g. Size:M Medium Size
| | L | e.g. Size:L Large Size
| | XL | e.g. Size:XL Extra Large Size
**Priority** | | **Categories corresponding to the priority of the scenario, story, enhancment, or bug. Used by the team in planning an iteration**
| | High | High Priority
| | Medium | Medium Priority
| | Low | Low Priority
