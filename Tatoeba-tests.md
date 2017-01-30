# Priorities

* Stuff we need to fix before deploying on prod
  * [PrivateMessages](#privatemessages)
  * [Sentences](#sentences)
  * [SentencesLists](#sentenceslists)
  * [Tags](#tags)
  * [Transcriptions](#transcriptions)

* Stuff we can fix after deploying on prod
  * [Imports](#imports): it's not used often, it can only be used by admins, and mass imports can wait, we're not in a race to get more sentences.
  * [Tools](#tools) and [Sinograms](#sinograms): the "Tools" page is not reachable from anywhere on the UI. These tools are rarely (if not never) used by users so there's no pressure to fix them quick.


# Activities

* adopt_sentences
  * :white_check_mark:  The filter "Filter by language" displays orphan sentences in selected language.
* improve_sentences
  * :white_check_mark: Page is displayed properly.
  * :warning: But if testing from an empty database, this page will not have the correct links because the tags are not initialized in the tags table.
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
  * :grey_question: Currently cannot test.


# Autocompletions

* request
  * :grey_question: Currently cannot test.


# Collections

* add_sentence
  * :white_check_mark: Adding a rating to a sentence works.
* delete_sentence
  * :white_check_mark: Removing a rating from a sentence works.
* of
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Filters are working.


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
  * :white_check_mark: Favorites are displayed properly.
  * :white_check_mark: I can remove a favorite.
  * :white_check_mark: I can undo after removing.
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
  * :white_check_mark: Link is added, and translations are properly refreshed.
* delete
  * :white_check_mark: Link is removed, and translations are properly refreshed.


# Pages

* index
  * :white_check_mark:  Page for non-authenticated users is displayed properly.
  * :white_check_mark:  Page for authenticated users is displayed properly.
* contribute
  * :white_check_mark: Page is displayed properly.
* about
  * :white_check_mark:  Page is displayed properly.
* contact
  * :white_check_mark:  Page is displayed properly.
* help
  * :white_check_mark: Page is displayed properly.
* downloads
  * :white_check_mark:  Page is displayed properly.
* terms_of_use
  * :white_check_mark:  Page is displayed properly.
* faq
  * :white_check_mark:  Redirects to wiki page.
* donate
  * :white_check_mark: Page is displayed properly.


# PrivateMessages

* index
  * :white_check_mark:  Redirects to inbox.
* folder
  * :white_check_mark:  Each folder shows correct title.
  * :warning: In Inbox and Trash: `Undefined index: draft_recpts`
* send
  * :white_check_mark: Private message is saved properly when "Send".
  * :x: Saving as draft doesn't work.
* show
  * :white_check_mark: Page is properly displayed.
* empty_folder
  * :white_check_mark: All PM's in trash are deleted.
* delete
  * :white_check_mark: PM is moved to Trash.
* restore
  * :white_check_mark: PM is restored properly for "Inbox" messages.
  * :x: PM is not restored for "Sent" messages.
* mark
  * :white_check_mark: Marking as unread works.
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
  * :white_check_mark: Coment is saved properly when notification needs to be sent.
* edit
  * :white_check_mark:  Editing comment works as expected.
* delete_comment
  * :white_check_mark:  Deleting comment works as expected.
* of_user
  * :white_check_mark:  Page is displayed properly.
* on_sentences_of_user
  * :white_check_mark: Page is displayed properly.
* hide_message
  * :white_check_mark:  Hiding comment works as expected.
* unhide_message
  * :white_check_mark:  Unhiding comment works as expected.


# Sentences

* index
  * :white_check_mark: Redirects properly to a random sentence.
* show
  * :white_check_mark: Page is displayed properly.
* go_to_sentence
  * :white_check_mark: Going to sentence with specific id works.
* add
  * :white_check_mark:  If I don't have any language yet in my profile, I see the warning that tells me to add a language.
  * :white_check_mark:  If I have one or more language, I see the form to add a sentence.
  * :white_check_mark:  I can add a new sentence and it appears as expected in the "Sentences added" block. 
* delete
  * :white_check_mark: Deleting a sentence without translations works properly.
  * :white_check_mark: Deleting a sentence with translations works properly (can only be done by admin).
* add_an_other_sentence
  * :white_check_mark:  I can a new sentence from activities/add_sentences.
* edit_sentence
  * :white_check_mark: Edited sentence is saved and logged properly.
* adopt
  * :white_check_mark:  I can adopt an orphan sentence.
* let_go
  * :white_check_mark:  I can unadopt a sentence I have added.
* save_translation
  * :white_check_mark: The translation is added properly.
* search
  * :white_check_mark: Search works.
* advanced_search
  * :white_check_mark: Advanced search form is displayed properly.
* show_all_in
  * :white_check_mark:  The filter "Sentences in" show correctly sentences in selected language.
  * :white_check_mark:  The filter "Show translations in" shows correctly translations in given language.
  * :grey_question: The filter "Only sentences with audio" could not be tested.
* random
  * :white_check_mark: Random sentence is returned.
* several_random_sentences
  * :white_check_mark: Otherwise random sentences are displayed properly. 
* of_user
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Sorting works.
  * :white_check_mark: "Filter by language" works.
* change_language
  * :white_check_mark: Changing the langauge of a sentence works.
* get_neighbors_for_ajax
  * :white_check_mark: Sentence id's for "next" and "previous" works.
* import
  * :white_check_mark:  Page shows the forms as expected.
* with_audio
  * :white_check_mark: Redirects as expected to audio/index.
* edit_correctness
  * :white_check_mark: Changing correctness works.
* edit_audio
  * :x: Leads to a "Database Error" when trying to save with an owner. It messes up every page where the sentence is displayed.
  * :x: Doesn't save when just selected "yes" without entering an owner.


# SentencesLists

* index
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Sorting works.
  * :x: Search doesn't work.
* collaborative
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Sorting works.
  * :x: Search doesn't work.
* show
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Sorting works.
* add
  * :white_check_mark: Creating a list works
* save_name
  * :white_check_mark: Edited name is saved properly.
* delete
  * :white_check_mark: Deleting a list works.
* add_sentence_to_list
  * :white_check_mark: Adding an existing sentence to list works.
* remove_sentence_from_list
  * :white_check_mark: The sentence is removed.
  * :warning: But there's a warning `array_map(): Argument #2 should be an array [APP/Model/Behavior/SphinxBehavior.php, line 267]`.
* of_user
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Sorting works.
  * :x: Search doesn't work.
* add_new_sentence_to_list
  * :white_check_mark: New sentence is added properly.
* set_as_public
  * :warning: I think we don't use this anymore.
* set_option
  * :white_check_mark: Options are saved properly.
  * :x: Inactive lists ("Who can add/remove sentences" -> "No one") not working. The option is saved, but is not applied: the user can still add sentences to the list.
* download
  * :white_check_mark: Page is displayed properly.
* export_to_csv
  * :white_check_mark: CSV file is generated properly.


# Sinograms

* index
  * Note: This is mapped to `/tools/search_hanzi_kanji`
  * :x: Some texts are missing.
* search
  * :x: 400 Bad request
* explode
  * :x: 400 Bad request 
* load_sinogram_informations
  * :grey_question: Can't test.
* load_example_sentence
  * :grey_question: Can't test.
* load_radicals
  * :grey_question: Not sure how to test.


# Stats

* sentences_by_language
  * :white_check_mark: Page is displayed properly.
  * :x: Note to self: SQL script to update language stats is broken due to removal of hasaudio.
* users_languages
  * :white_check_mark: Page is displayed properly.
* native_speakers
  * :white_check_mark: Page is displayed properly.


# Tags

* add_tag_post
  * :white_check_mark: Tag is added properly.
* add_tag
  * :white_check_mark: Tag is added properly.
* view_all
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Sorting works.
  * :x: Search doesn't work. There's some error `Notice (8): Indirect modification of overloaded property TagsController::$paginate has no effect [APP/Controller/TagsController.php, line 175]`
* remove_tag_from_sentence
  * :white_check_mark: Tag is removed properly.
* remove_tag_of_sentence_from_tags_show
  * :white_check_mark: Tag is removed properly.
* show_sentences_with_tag
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Sorting works.
  * :white_check_mark: Filter works.
* for_moderators
  * :white_check_mark: Page is displayed properly when no sentences.
  * :grey_question: Currently cannot test with sentences tagged two weeks ago or more.
* search
  * :white_check_mark: Redirects as expected to tags/view_all.


# Tools

* index
  * :white_check_mark: Page is displayed properly.
* furigana
  * :white_check_mark: Generation of furigana works fine otherwise.
* conversion_simplified_traditional_chinese
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Conversion seems to work.
* pinyin_converter
  * :white_check_mark: Page is displayed properly.
  * :x: When submitting: `The request has been black-holed`
* shanghainese_to_ipa
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Conversion seems to work.


# Transcriptions

* view
  * :grey_question: I'm not sure what this does.
* reset
  * :x: The request has been black-holed
* save
  * :white_check_mark: Saving/editing a transcription works properly.
* of
  * :white_check_mark: Page is displayed properly.


# User

* profile
  * :white_check_mark:  Profile is displayed properly.
* save_image
  * :white_check_mark: Uploading a profile pic works.
* remove_image
  * :white_check_mark: Removing profile pic works.
* save_basic
  * :white_check_mark:  Saving name, country, birthday, homepage, description works properly.
* save_settings
  * :white_check_mark: Settings are properly saved.
  * :white_check_mark: Settings are properly applied.
* save_password
  * :white_check_mark: Saving password works.
* edit_profile
  * :white_check_mark:  Page is displayed properly.
* settings
  * :white_check_mark:  Settings are displayed properly.


# Users

* index
  * :white_check_mark:  Page is displayed properly.
* edit
* delete
  * :white_check_mark:  User is deleted properly.
* login
  * :white_check_mark: Login page is displayed properly.
* check_login
  * :white_check_mark: Logging in works.
* logout
  * :white_check_mark: Logging out works.
* register
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: I managed to register. I previously had errors in but I cannot reproduce them anymore.
  * :white_check_mark: The new user is created properly in database.
  * :white_check_mark: After registration, the user is redirected to the homepage.
  * :white_check_mark: After registration, the user is automatically logged in.
* new_password
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: Password is reset.
  * :grey_question: Didn't test if email is properly sent.
* search
  * :white_check_mark: Searching by username works.
* show
  * :white_check_mark: Page is displayed properly.
* all
  * :white_check_mark: Page is displayed properly.
* check_username
  * :white_check_mark: Checking if username already exists works.
* check_email
  * :white_check_mark: Checking if email already exists works.
* for_language
  * :white_check_mark: Page is displayed properly.


# UsersLanguages

* save
  * :white_check_mark: Language is created/edited properly.
* delete
  * :white_check_mark: Language is removed properly.

# Vocabulary

* of
  * :white_check_mark: Page is displayed properly-
* add
  * :white_check_mark: Page is displayed properly.
* add_sentences
  * :white_check_mark: Page is displayed properly.
* save
  * :white_check_mark: I can add new vocabulary items.
* remove
  * :white_check_mark: I can remove vocabulary items from my list.
* save_sentence
  * :white_check_mark: Sentences are added properly. Count for vocabulary item is updated.


# Wall

* index
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: I can expand/collapse replies.
  * :white_check_mark: Clicking on "reply" opens the reply form, and I can submit a reply.
* save
  * :white_check_mark:  Posting a new message works properly.
* save_inside
  * :white_check_mark: Reply is saved properly.
* edit
  * :white_check_mark:  Editing a message works.
* delete_message
  * :white_check_mark:  Deleting a message works.
* show_message
  * :white_check_mark: Page is displayed properly.
  * :white_check_mark: I can expand/collapse replies.
  * :white_check_mark: Clicking on "reply" opens the reply form, and I can submit a reply.
* messages_of_user
  * :white_check_mark:  Page is displayed properly.
* hide_message
  * :white_check_mark:  Hiding works.
* unhide_message
  * :white_check_mark:  Unhiding works.