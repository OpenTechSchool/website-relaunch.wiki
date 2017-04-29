
## Adding a city

If you want to add a new city to the site, follow these steps:

* Create a file in the `_cities` directory.  It should have a `.md` extension.

  The file name is important and will be used as the key in several places, eg.
  the applicable RSS feed, relevant Discourse category, default Meetup page,
  and CSS class.  We will refer to it as `$city` from here on.

* Add a preamble, looking like this, to the top of the file:

  <!-- To people reading this file's source, it's actually:

    ---
    title: ...
    ...
    ---

  -->

  <pre>
  &#45;&#45;&#45;
  title: My City
  location: City, Country
  &#45;&#45;&#45;
  </pre>

  `title` and `location` are the name and the geographic context of your city,
  respectively, in your preferred locale used for formatting only.  That means
  --- depending on your cultural background --- `Berlin, Germany` and
  `Washington, DC` are both perfectly fine.

* Add members to your city:

  * Add the `members` key to your preamble and have its value be a bullet list
    with all your members' opentechschool.org usernames, for example:

        members:
          - alice
          - bob

    (See below for members without an opentechschool.org account.)

  * Explain the usernames in `_data/names.yml`.  (This *should* have been done
    by [team.tech@](mailto:team.tech@opentechschool.org) when they set up the
    user, if they knew her real name.)  It is a simple mapping between username
    and real name, such as:

        alice: Alice Smith
        bob: Bob Johnson

  * Put images into `images/team/`, named like their opentechschool.org
    account and ending in `.jpg`.

  * ***Caveat for non-opentechschool.org accounts:***  If you are adding
    members to your chapter which do not yet have an opentechschool.org
    account, you can use an alternative syntax:

        members:
          - charlie: Charlie Jones

    The first value acts as an image key, the second as a name.  It is not
    possible to add emails for non-opentechschool.org accounts for privacy
    reasons.  (While we are confident that opentechschool.org accounts won't
    receive large amounts of spam, we can't guarantee that for third-party
    accounts and thus wouldn't want to publish them unmasked on the Web.)
