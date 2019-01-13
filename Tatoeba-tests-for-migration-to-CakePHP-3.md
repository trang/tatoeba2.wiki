# ActivitiesController

* [adopt_sentences](https://dev.tatoeba.org/eng/activities/adopt_sentences) ✔️
  - Filtering by language works
* [improve_sentences](https://dev.tatoeba.org/eng/activities/improve_sentences) ✔️
* [translate_sentences](https://dev.tatoeba.org/eng/activities/translate_sentences) ✔️
  - Default order is random
  - Form works
* [translate_sentences_of/{user}](https://dev.tatoeba.org/eng/activities/translate_sentences_of/TRANG) ✔️
  - Filtering by language works
  - Error message if username [doesn't exist](https://dev.tatoeba.org/eng/activities/translate_sentences_of/sdfsdfsf)

# AudioController

* [import](https://dev.tatoeba.org/eng/audio/import) ❌ 
  * Not migrated yet.
* [index](https://dev.tatoeba.org/eng/audio/index) ✔️
  * Filtering by language works
* [of/{user}](https://dev.tatoeba.org/eng/audio/of/CK) ⚠️ 
  * Need to check the license info
* save_settings ❌ - Can be tested from [audio/of/{current_user}](https://dev.tatoeba.org/eng/audio/of/TRANG) page
  * Not migrated yet.

# AutocompletionsController

* [request](https://dev.tatoeba.org/eng/autocompletions/request/am) ❔ 
  * Can't test, need to install suggestd.

# CollectionsController

* add_sentence ✔️ - can be tested from the rating buttons on sentence menu
* delete_sentence ✔️ - can be tested from the rating buttons on sentence menu
* [of/{user}](https://dev.tatoeba.org/eng/collections/of/TRANG) ✔️
  * Sorting works.
  * Filtering works.

# ContributionsController

* [index](https://dev.tatoeba.org/eng/contributions/index) ✔️
  * Filtering by language works.
* [latest](https://dev.tatoeba.org/eng/contributions/latest) ✔️
  * Filtering by language works.
* [activity_timeline](https://dev.tatoeba.org/eng/contributions/activity_timeline) ✔️
* [of/{user}](https://dev.tatoeba.org/eng/contributions/of_user/TRANG) ✔️

# FavoritesController

* [of_user/{user}](https://dev.tatoeba.org/eng/favorites/of_user/TRANG) ⚠️ 
  * Is missing the "X" next to each sentence, to remove from favorites.
* add_favorite - Can be tested by clicking the favorite button from sentence menu ✔️ 
* remove_favorite Can be tested by clicking the favorite button from sentence menu ✔️

# ImportsController

* import_single_sentences ❌ 
* import_sentences_with_translation ❌ 

**Notes:** probably won't take care of this before the migrated version is stable.

# LicensingController

* [switch_my_sentences](https://tatoeba.org/eng/licensing/switch_my_sentences) ✔️

# LinksController

* add ✔️ - Can be tested (as advanced contributor or higher) by clicking the link button next to a translation
* delete ✔️ - Can be tested (as advanced contributor or higher) by clicking the link button next to a translation

# PagesController

* [index](https://dev.tatoeba.org/eng/index) ✔️
  * Is different if authenticated or not
* [about](https://dev.tatoeba.org/eng/about) ✔️
* [contact](https://dev.tatoeba.org/eng/contact) ✔️
* [help](https://dev.tatoeba.org/eng/help) ✔️
* [downloads](https://dev.tatoeba.org/eng/downloads) ✔️
* [terms_of_use](https://dev.tatoeba.org/eng/terms_of_use) ✔️
* faq ✔️
  * Redirects to wiki.
* [donate](https://dev.tatoeba.org/eng/donate) ✔️

# PrivateMessagesController

* folder ✔️
  * [Inbox](https://dev.tatoeba.org/eng/private_messages/folder/Inbox) ok
  * [Drafts](https://dev.tatoeba.org/eng/private_messages/folder/Drafts) ok
  * [Sent](https://dev.tatoeba.org/eng/private_messages/folder/Sent) ok
  * [Trash](https://dev.tatoeba.org/eng/private_messages/folder/Trash) ok
* send ❌ 
  * Tried to send a PM to `trangtest123`, it didn't work.
* show ✔️
* empty_folder ✔️
* delete ✔️
* restore ✔️
* mark ✔️
* write ✔️

# SController

* [s/{id}](https://dev.tatoeba.org/eng/s/s/123) ❌ 
  * Translations not displayed.

# SentenceAnnotationsController

* index ❌ 
* show ❌ 
* save ❌ 
* delete ❌ 
* search ❌ 
* replace ❌ 
* last_modified ❌ 

**Note:** probably won't take care of this before the migrated version is stable.

# SentenceCommentsController

* [index](https://dev.tatoeba.org/eng/sentence_comments/index)
  * Filtering by language works.
* [show/{sentenceId}](https://dev.tatoeba.org/eng/sentence_comments/show/1) ❌ 
  * Should redirect to sentence page of sentence #1.
* save ✔️ 
* edit ✔️ 
  * Time of editing appears on the comment header.
* delete_comment ✔️ 
* [of_user/{user}](https://dev.tatoeba.org/eng/sentence_comments/of_user/Guybrush88) ✔️ 
* [on_sentences_of_user/{user}](https://dev.tatoeba.org/eng/sentence_comments/on_sentences_of_user/Guybrush88) ❌ 
  * Buttons in comment menu don't have the proper ID.
* hide_message ✔️ 
* unhide_message ✔️ 

# SentencesController

* [show/{sentenceId}](https://dev.tatoeba.org/eng/sentences/show/1) ⚠️ 
  * Audio radio button not properly selected.
* go_to_sentence ✔️ - Can be tested from the "Show sentence #:" input on sentence's page
* [add](https://dev.tatoeba.org/eng/sentences/add) ✔️ 
* delete ✔️
  * Regular users cannot delete other users sentences.
* add_an_other_sentence ✔️
* edit_sentence ✔️
* adopt ✔️
* let_go ✔️
* save_translation ✔️
* search ⚠️ 
  * Owner criteria not working.
  * Tags criteria not working.
* advanced_search ✔️
* [show_all_in/{lang}/{translationsLang}](https://dev.tatoeba.org/eng/sentences/show_all_in/eng/none) ✔️ 
  * Filters are working.
* [random](https://dev.tatoeba.org/eng/sentences/show/random) ✔️ 
* [of_user/{user}](https://dev.tatoeba.org/eng/sentences/of_user/TRANG) ✔️ 
  * Filtering by language works.
* change_language ✔️ 
* get_neighbors_for_ajax ⚠️ 
  * "Language for previous, next or random sentence" doesn't work
* import ⚠️ 
  * Page displays properly but the features are not migrated yet.
* [with_audio](https://dev.tatoeba.org/eng/sentences/with_audio) ✔️ 
  * Filter by language works.
* edit_correctness ❌ 
* edit_audio ❌ 
* edit_license ✔️ 

# SentencesListsController

* [index](https://dev.tatoeba.org/eng/sentences_lists/index) ✔️  
  * Search works.
* [collaborative](https://dev.tatoeba.org/eng/sentences_lists/collaborative) ✔️ 
  * Search works.
* [show/{listId}](https://dev.tatoeba.org/eng/sentences_lists/show/3584) ✔️   
  * "Show translations" filter not working with new design.
* add ✔️  
* save_name ✔️ 
* delete ✔️  
* add_sentence_to_list ✔️ 
* remove_sentence_from_list ✔️ 
* [of_user/{user}](https://dev.tatoeba.org/eng/sentences_lists/of_user/sysko) ✔️
* add_new_sentence_to_list ⚠️ 
  * Editing the sentence or deleting it right after it was added doesn't work.
* set_option ✔️ 
* [download](https://dev.tatoeba.org/eng/sentences_lists/download/7358) ✔️ 
* export_to_csv ✔️ 

# StatsController

* [sentences_by_language](https://dev.tatoeba.org/eng/stats/sentences_by_language) ✔️ 
* [users_languages](https://dev.tatoeba.org/eng/stats/users_languages) ✔️ 
* [native_speakers](https://dev.tatoeba.org/eng/stats/native_speakers) ✔️ 

# TagsController

* add_tag_post ✔️ 
* add_tag ⚠️ 
  * `Tag 'OK' already exists for sentence #358607, or cannot be added` even though tag was not added. This applies to any tag, not just the OK tag.
* [view_all](https://dev.tatoeba.org/eng/tags/view_all) ✔️ 
  * Search works.
* remove_tag_from_sentence ✔️ 
* remove_tag_of_sentence_from_tags_show ✔️ 
* [show_sentences_with_tag/{tagId}](https://dev.tatoeba.org/eng/tags/show_sentences_with_tag/9482) ✔️ 
* search ⚠️ 
  * Total not properly displayed in title 

# ToolsController  

⚠️ No need to test. We're probably removing this for good.

# TranscriptionsController

* view ❌ 
* save ❌ 
* [of/{user}](https://dev.tatoeba.org/eng/transcriptions/of/gillux) ✔️ 

# UserController

* [profile/{user}](https://dev.tatoeba.org/eng/user/profile/TRANG) ✔️ 
* save_image ✔️ 
* remove_image ✔️ 
* save_basic ✔️ 
* save_settings ✔️ 
* save_password ✔️ 
* edit_profile ✔️ 
* settings ✔️ 
* language ✔️ 

# UsersController

* [index](https://dev.tatoeba.org/eng/users/index) ❌ 
* edit ✔️ 
* delete ✔️ 
* [login](https://dev.tatoeba.org/eng/users/login) ✔️ 
* check_login ✔️ 
* logout ✔️ 
* [register](https://dev.tatoeba.org/eng/users/register) ✔️ 
* new_password ✔️ 
* search ✔️ 
* [show/{userId}](https://dev.tatoeba.org/eng/users/show/5) ✔️ 
* [all](https://dev.tatoeba.org/eng/users/all) ✔️ 
* check_username ✔️ 
* check_email ✔️ 
* [for_language/{lang}](https://dev.tatoeba.org/eng/users/for_language/eng) ✔️ 

# UsersLanguagesController

* save ✔️ 
* delete ✔️ 

# VocabularyController

* [of/{user}](https://dev.tatoeba.org/eng/vocabulary/of/TRANG) ✔️ 
* [add](https://dev.tatoeba.org/eng/vocabulary/add) ✔️ 
* [add_sentences](https://dev.tatoeba.org/eng/vocabulary/add_sentences) ✔️ 
  * Filtering by language works.
* save ✔️ 
* remove ✔️ 
* save_sentence ✔️ 

# WallController

* [index](https://dev.tatoeba.org/eng/wall/index) ✔️ 
* save ✔️ 
* save_inside ✔️ 
* edit ✔️ 
* delete_message ✔️ 
* [show_message/{id}](https://dev.tatoeba.org/eng/wall/show_message/18) ✔️ 
* [messages_of_user/{userId}](https://dev.tatoeba.org/eng/wall/messages_of_user/Guybrush88) ✔️ 
* hide_message ✔️ 
* unhide_message ✔️ 

