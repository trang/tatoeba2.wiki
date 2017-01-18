# Activities

* add_sentences
  * :white_check_mark:  If I don't have any language yet in my profile, I see the warning that tells me to add a language.
  * :white_check_mark:  If I have one or more language, I see the form to add a sentence.
  * :white_check_mark:  I can add a new sentence and it appears as expected in the "Sentences added" block. 
* adopt_sentences
  * :white_check_mark:  The filter "Filter by language" displays orphan sentences in selected language.
* improve_sentences
  * :x: There's an error `Notice (8): Undefined index: Tag [APP/Model/Tag.php, line 239]`. The links to the tags (@change, @check, etc) are missing a parameter.
* translate_sentences
  * :white_check_mark:  "Search for untranslated sentences" redirects to correct search results URL. The search seems to not be working though.
  * :white_check_mark:  "Display random sentences" redirects properly to page with random sentences.


# Audio

* import
  * :white_check_mark:  The page is accessible only to admins.
  * :grey_question: Currently cannot test the page, haven't configured stuff for audio.
* index
  * :white_check_mark:  Page shows up properly when there's no audio.
  * :grey_question: Currently cannot test when there's audio.
* save_settings
  * :x: Leads to a "Database Error" when trying to save with an owner. It messes up every page where the sentence is displayed.
  * :x: Doesn't save when just selected "yes" without entering an owner.


# Autocompletions

* request
  * :grey_question: Currently cannot test.


# Collections

* add_sentence
  * :grey_question: Currently cannot test.
* delete_sentence
  * :grey_question: Currently cannot test.
* of
  * :white_check_mark:  Page looks fine when feature is disabled, and user has 0 sentences in collection.
  * :grey_question: Currently cannot test the filters.


# Contributions

* index
  * :white_check_mark:  Contribution logs are displayed as expected.
* latest
  * :white_check_mark:  Latest contribtions are displayed as expected.
  * :white_check_mark:  Filter by language works fine.
* activity_timeline
  * :white_check_mark:  Stats are displayed as expected.
* of_user
  * :white_check_mark:  Contribution logs are displayed as expected.


# Favorites

* of_user
  * :x: All the favorited sentences show up as "Sentence #{id} has been deleted."
* add_favorite
  * :white_check_mark:  Favorite is added properly.
* remove_favorite
  * :white_check_mark:  Favorite is removed properly.


# Imports

* import_single_sentences
  * :x: Tried to import a file with 1 sentence in it. Got error `Undefined index: Sentence`.
* import_sentences_with_translation
  * :x: Tried to import a file with 1 sentence and 1 translation. Got error `Undefined index: Sentence`.


# Links

* add
  * :x: 400 Bad request
* delete
  * :x: 400 Bad request


# Pages

* index
  * :white_check_mark:  Page for non-authenticated users is displayed properly.
  * :white_check_mark:  Page for authenticated users is displayed properly.
* contribute
  * :x: The block "How can you contribute" is missing text.
* about
  * :white_check_mark:  Page is displayed properly.
* contact
  * :white_check_mark:  Page is displayed properly.
* help
  * :x: Text is missing here and there.
* downloads
  * :white_check_mark:  Page is displayed properly.
* terms_of_use
  * :white_check_mark:  Page is displayed properly.
* faq
  * :white_check_mark:  Redirects to wiki page.
* donate
  * :x: Text is missing oin "How to donate".


# PrivateMessages

* index
  * :white_check_mark:  Redirects to inbox.
* folder
  * :white_check_mark:  Each folder shows correct title.
  * :grey_question: Currently can't test if content is displayed properly.
* send
  * :x: `The request has been black-holed`
* show
  * :grey_question: Currently cannot test.
* empty_folder
  * :grey_question: Currently cannot test.
* delete
  * :grey_question: Currently cannot test.
* restore
  * :grey_question: Currently cannot test.
* mark
  * :grey_question: Currently cannot test.
* write
  * :white_check_mark:  Form to write private message is displayed properly.


# S

* s
  * :white_check_mark:  Page is displayed properly.


# SentenceAnnotations

* index
  * :white_check_mark:  Page is displayed properly.
* show
  * :white_check_mark:  Page is displayed properly.
* save
  * :white_check_mark:  Info is save properly.
* delete
  * :white_check_mark:  Meaning is deleted properly.
* search
  * :warning: Search results seem ok but there's an error `Undefined index: Sentence`.
* replace
  * :white_check_mark:  String is properly replaced.
* last_modified
  * :white_check_mark:  Page is displayed properly.


# SentenceComments

* index
  * :white_check_mark:  Page is displayed properly.
  * :white_check_mark:  "Filter by language" works as expected.
* show
  * :white_check_mark:  Redirects to sentence's page as expected... but do we ever use this?
* save
  * :white_check_mark:  Comment is saved properly when no notification needs to be sent.
  * :grey_question: `Fatal Error` when notifications needs to be sent, but that's maybe due to config.
* edit
  * :white_check_mark:  Editing comment works as expected.
* delete_comment
  * :white_check_mark:  Deleting comment works as expected.
* of_user
  * :white_check_mark:  Page is displayed properly.
* on_sentences_of_user
  * :grey_question: Currently can't really be tested.
* hide_message
  * :white_check_mark:  Hiding comment works as expected.
* unhide_message
  * :white_check_mark:  Unhiding comment works as expected.


# Sentences

* index
* show
* go_to_sentence
* add
* delete
* add_an_other_sentence
  * :white_check_mark:  I can a new sentence from activities/add_sentences.
* edit_sentence
  * :x: Editing a sentence returns a 400 Bad request.
* adopt
  * :white_check_mark:  I can adopt an orphan sentence.
* let_go
  * :white_check_mark:  I can unadopt a sentence I have added.
* save_translation
  * :warning: I have some warnings when adding a translation to a sentence. The translation is still added properly.
* search
* advanced_search
* show_all_in
  * :white_check_mark:  The filter "Sentences in" show correctly sentences in selected language.
  * :white_check_mark:  The filter "Show translations in" shows correctly translations in given language.
  * :grey_question: The filter "Only sentences with audio" could not be tested.
* random
* several_random_sentences
* of_user
* change_language
* get_neighbors_for_ajax
* import
  * :white_check_mark:  Page shows the forms as expected.
* with_audio
* edit_correctness
* edit_audio


# SentencesLists

* index
* collaborative
* show
* add
* save_name
* delete
* add_sentence_to_list
* remove_sentence_from_list
* of_user
* add_new_sentence_to_list
* set_as_public
* set_option
* download
* export_to_csv


# Sinograms

* index
* search
* explode
* load_sinogram_informations
* load_example_sentence
* load_radicals


# Stats

* sentences_by_language
* users_languages
* native_speakers


# Tags

* add_tag_post
* add_tag
* view_all
* remove_tag_from_sentence
* remove_tag_of_sentence_from_tags_show
* show_sentences_with_tag
* for_moderators
* search


# Tools

* index
* romaji_furigana
* furigana
* conversion_simplified_traditional_chinese
* pinyin_converter
* shanghainese_to_ipa


# Transcriptions

* view
* reset
* save
* of


# User

* profile
  * :white_check_mark:  Profile is displayed properly.
* save_image
* remove_image
* save_basic
  * :white_check_mark:  Saving name, country, birthday, homepage, description works properly.
* save_settings
* save_password
* edit_profile
  * :white_check_mark:  Page is displayed properly.
* settings
  * :white_check_mark:  Settings are displayed properly.


# Users

* index
  * :white_check_mark:  Page is displayed properly.
* edit
* delete
* login
* check_login
* logout
* register
* new_password
* search
* show
* all
* check_username
* check_email
* for_language


# UsersLanguages

* save
* delete


# Vocabulary

* of
* add
* add_sentences
* save
* remove
* save_sentence


# Wall

* index
  * :white_check_mark:  Page is displayed properly when there's no replies to a message.
  * :grey_question: Cannot test what it looks like when there are replies.
  * :x: Cannot reply to a thread from index page. Clicking on "reply" does nothing.
* save
  * :white_check_mark:  Posting a new message works properly.
* save_inside
  * :x: 400 Bad request
* edit
  * :white_check_mark:  Editing a message works.
* delete_message
  * :white_check_mark:  Deleting a message works.
* update_thread_date
  * :grey_question: Currently cannot test.
* show_message
  * :white_check_mark:  Page is displayed properly when there's no replies to a message.
  * :white_check_mark:  Clicking on "reply" works from here, contrary to the index page.
  * :grey_question: Cannot test what it looks like when there are replies.
* messages_of_user
  * :white_check_mark:  Page is displayed properly.
* hide_message
  * :white_check_mark:  Hiding works.
* unhide_message
  * :white_check_mark:  Unhiding works.
