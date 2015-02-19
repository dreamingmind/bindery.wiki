Workshop Model creates several properties that contain groupings of workshops.

These properties are populated on instantiation of the Model so they are always ready to use.

``` php
    /**
     * @var array $workshops_all array of all workshop data
     * contains all related content and images
     * contains current and future sessions and dates
     */
    var $workshops_all = false;

    /**
     * @var array $workshops_potential array of workshops_all that didn't return sessions
     */
    var $workshops_potential = false;

    /**
     * @var array $workshops_upcoming contains the members of workshops_all array
     * containing only those with sessions with dates in the future
     */
    var $workshops_upcoming = false;

    /**
     * @var array $workshops_now contains the members of workshops_all array
     * containing only those with sessions where the date is today
     */
    var $workshops_now = false;

    /**
     * @var array $workshops_featured contains a member of workshops_all array
     * containing only the one determined to be the best workshop to feature
     */
    var $workshops_featured = false;

    /**
     * @var array $workshops_featured contains a member of workshops_all array
     * which are grouping records; they aren't workshops but are containers for related workshops
     */
    var $workshops_landing = false;

```