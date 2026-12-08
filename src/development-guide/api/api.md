---
title: API
category: api
order: 10
---

This page describes how to execute various abapGit tasks using your code. 

:::warning
These classes and methods have existed for quite some time and are stable. 
However, they do **not** provide a guaranteed API. Future changes are a possibility.
:::

Repositories are handled through interfaces. A repository is a `zif_abapgit_repo`; an online repository is also a `zif_abapgit_repo_online`:

```abap
DATA li_repo        TYPE REF TO zif_abapgit_repo.
DATA li_repo_online TYPE REF TO zif_abapgit_repo_online.
```

## Repositories ##

### Create Online ###

Create a new abapGit repository for a given online project and branch and associate it with an SAP package:

```abap
DATA(li_repo) = zcl_abapgit_repo_srv=>get_instance( )->new_online(
  iv_url         = lv_url
  iv_branch_name = lv_branch_name " optional
  iv_package     = lv_package ).
```

Optional parameters correspond to the input fields of "New Online" in abapGit (`iv_display_name`, `iv_folder_logic`, `iv_labels`, `iv_ign_subpkg`, `iv_main_lang_only`, `iv_abap_lang_vers`).

### Create Offline ###

Create a new abapGit repository for an offline project and associate it with an SAP package:

```abap
DATA(li_repo) = zcl_abapgit_repo_srv=>get_instance( )->new_offline(
  iv_name    = lv_name_of_repo
  iv_package = lv_package ).
```

Optional parameters correspond to the input fields of "New Offline" in abapGit (`iv_folder_logic`, `iv_labels`, `iv_ign_subpkg`, `iv_main_lang_only`, `iv_abap_lang_vers`).

### List ###

Get a list of repository instances:

```abap
" All repositories
DATA(lt_repos) = zcl_abapgit_repo_srv=>get_instance( )->list( ).

" Only offline repositories
lt_repos = zcl_abapgit_repo_srv=>get_instance( )->list( iv_offline = abap_true ).

" Only online repositories
lt_repos = zcl_abapgit_repo_srv=>get_instance( )->list( iv_offline = abap_false ).

" Only your favorite repositories (you can also use iv_offline as above)
lt_repos = zcl_abapgit_repo_srv=>get_instance( )->list_favorites( ).
```

Get a structured list of all repositories with properties and local settings:

```abap
DATA(lt_list) = zcl_abapgit_persist_factory=>get_repo( )->list( ).
```

### Read ###

Get an instance of a repository:

```abap
DATA(li_repo) = zcl_abapgit_repo_srv=>get_instance( )->get( lv_key ).
```

Cast to an online repository:

```abap
IF li_repo->is_offline( ) = abap_false.
  li_repo_online ?= li_repo.
ENDIF.
```

Get a structure containing all properties and local settings of a repository:

```abap
DATA(ls_repo) = zcl_abapgit_persist_factory=>get_repo( )->read( lv_key ).
```

### Find ###

Find the repository for a given SAP package:

```abap
zcl_abapgit_repo_srv=>get_instance( )->get_repo_from_package(
  EXPORTING
    iv_package = '$ABAPGIT'
  IMPORTING
    ei_repo    = li_repo
    ev_reason  = lv_reason ).
```

Find the repository for a given URL:

```abap
zcl_abapgit_repo_srv=>get_instance( )->get_repo_from_url(
  EXPORTING
    iv_url    = lv_url
  IMPORTING
    ei_repo   = li_repo
    ev_reason = lv_reason ).
```

### Delete ###

Remove an abapGit repository (the objects in SAP packages remain untouched):

```abap
zcl_abapgit_repo_srv=>get_instance( )->delete( li_repo ).
```

### Purge ###

Delete all objects that are part of an abapGit repository (i.e. full uninstall):

```abap
DATA(ls_checks) = li_repo->delete_checks( ).
IF ls_checks-transport-required = abap_true.
  ls_checks-transport-transport = 'SIDK900000'. "transport request
ENDIF.

DATA(li_log) = zcl_abapgit_repo_srv=>get_instance( )->purge(
  ii_repo      = li_repo
  is_checks    = ls_checks
  iv_keep_repo = abap_false ). " abap_true deletes the objects but keeps the repository
```

### Status ###

Get the status of all files included in a repository:

```abap
DATA(lt_result) = zcl_abapgit_repo_status=>calculate( li_repo ).
```


*******************************

## Online Repository ##

The following tasks are supported for online repositories only (`li_repo_online TYPE REF TO zif_abapgit_repo_online`).

**Note:** Certain tasks will require authentication (user/password or token). In such cases, you will have to provide the login details upfront (see [#1331](https://github.com/abapGit/abapGit/issues/1331) for details), authentication can also be set via user exit or configured in SM59.

```abap
" User and password
zcl_abapgit_login_manager=>set_basic(
  iv_uri      = li_repo_online->get_url( )
  iv_username = lv_username
  iv_password = lv_password ).

" or a token
zcl_abapgit_login_manager=>set_bearer(
  iv_uri   = li_repo_online->get_url( )
  iv_token = lv_token ).
```

Or you can include the abapGit password dialog into your custom programs with this code:

```abap
TABLES: sscrfields.

INCLUDE zabapgit_password_dialog.

INITIALIZATION.
  lcl_password_dialog=>on_screen_init( ).

AT SELECTION-SCREEN OUTPUT.
  IF sy-dynnr = lcl_password_dialog=>c_dynnr.
    lcl_password_dialog=>on_screen_output( ).
  ENDIF.

AT SELECTION-SCREEN.
  IF sy-dynnr = lcl_password_dialog=>c_dynnr.
    lcl_password_dialog=>on_screen_event( sscrfields-ucomm ).
  ENDIF.
```

### List Branches ###

Get a list of all branches (including `main` branch):

```abap
DATA(li_branches) = zcl_abapgit_git_transport=>branches( li_repo_online->get_url( ) ).
DATA(lt_list) = li_branches->get_branches_only( ).
```

### Switch Branch ###

Switch the abapGit repository to a different branch:

```abap
li_repo_online->select_branch( lv_name ). " full name, e.g. refs/heads/feature
```

### Create Branch ###

Create a new branch in an online repository. Parameter `iv_from` (a commit SHA1) is optional; if it is not set, the branch is created from the currently checked-out commit of the repository. The repository is then switched to the new branch:

```abap
li_repo_online->create_branch( lv_name ). " full name, e.g. refs/heads/feature
```

### Delete Branch ###

Delete a branch of an online repository:

```abap
DATA(li_branches) = zcl_abapgit_git_transport=>branches( li_repo_online->get_url( ) ).
DATA(ls_branch) = li_branches->find_by_name( lv_name ).

zcl_abapgit_git_porcelain=>delete_branch(
  iv_url    = li_repo_online->get_url( )
  is_branch = ls_branch ).
```

### Push Changes ###

Push changes to an online repository:

```abap
DATA li_log        TYPE REF TO zif_abapgit_log.
DATA li_background TYPE REF TO zif_abapgit_background.
DATA lt_settings   TYPE zif_abapgit_background=>ty_settings_tt.

CREATE OBJECT li_log TYPE zcl_abapgit_log.
CREATE OBJECT li_background TYPE zcl_abapgit_background_push_au. " or zcl_abapgit_background_push_fi

li_background->run(
  ii_repo_online = li_repo_online
  ii_log         = li_log
  it_settings    = lt_settings ).
```

Alternative 1: implement your logic using interface `zif_abapgit_background` (see
[Background Package](https://github.com/abapGit/abapGit/tree/main/src/background) for details).

Alternative 2: Use the following code to add files to staging and push them to the repository. `zif_abapgit_repo_push` runs the push user exits (`VALIDATE_BEFORE_PUSH`, `VALIDATE_AFTER_PUSH`) and commits the database changes, just like a push from the abapGit UI.

```abap
METHOD stage_and_push.

  DATA: li_repo_online TYPE REF TO zif_abapgit_repo_online,
        ls_comment     TYPE zif_abapgit_git_definitions=>ty_comment,
        lo_stage       TYPE REF TO zcl_abapgit_stage.

  li_repo_online ?= zcl_abapgit_repo_srv=>get_instance( )->get( iv_key ).

  CREATE OBJECT lo_stage.

  DATA(ls_files) = zcl_abapgit_stage_logic=>get_stage_logic( )->get( li_repo_online ).

  LOOP AT ls_files-local ASSIGNING FIELD-SYMBOL(<ls_local>).
    lo_stage->add(
      iv_path     = <ls_local>-file-path
      iv_filename = <ls_local>-file-filename
      iv_data     = <ls_local>-file-data ).
  ENDLOOP.

  DATA(li_user) = zcl_abapgit_env_factory=>get_user_record( ).

  ls_comment-committer-name  = li_user->get_name( sy-uname ).
  ls_comment-committer-email = li_user->get_email( sy-uname ).
  ls_comment-comment         = 'My Commit'.

  zcl_abapgit_repo_factory=>get_repo_push( li_repo_online )->push(
    is_comment = ls_comment
    io_stage   = lo_stage ).

ENDMETHOD.
```

### Pull Changes ###

Pull changes from an online repository:

```abap
DATA li_log        TYPE REF TO zif_abapgit_log.
DATA li_background TYPE REF TO zif_abapgit_background.
DATA lt_settings   TYPE zif_abapgit_background=>ty_settings_tt.

CREATE OBJECT li_log TYPE zcl_abapgit_log.
CREATE OBJECT li_background TYPE zcl_abapgit_background_pull.

li_background->run(
  ii_repo_online = li_repo_online
  ii_log         = li_log
  it_settings    = lt_settings ).
```

Alternative 1: implement your logic using interface `zif_abapgit_background` (see
[Background Package](https://github.com/abapGit/abapGit/tree/main/src/background) for details).

Alternative 2: Use the following code to trigger the pull. `zif_abapgit_repo_pull` runs the same steps as a pull from the abapGit UI: user exit `VALIDATE_BEFORE_PULL`, deletion of the objects you confirmed, and deserialization.

```abap
METHOD pull.

  DATA: li_repo   TYPE REF TO zif_abapgit_repo,
        li_pull   TYPE REF TO zif_abapgit_repo_pull,
        li_log    TYPE REF TO zif_abapgit_log,
        ls_checks TYPE zif_abapgit_definitions=>ty_deserialize_checks.

  li_repo = zcl_abapgit_repo_srv=>get_instance( )->get( iv_key ).
  li_pull = zcl_abapgit_repo_factory=>get_repo_pull( li_repo ).

  ls_checks = li_pull->checks( ).

* the code must decide what to do with warnings, see example below
  ls_checks = decisions( ls_checks ).

  li_log = li_pull->pull( ls_checks ).

ENDMETHOD.

METHOD decisions.

* this part can be handled by presenting the warnings to the user in UI, or set via logic in code
* this is an example, adjust to fit your business requirements
* decision fields must be filled with zif_abapgit_definitions=>c_yes ('Y') or c_no ('N')

  rs_checks = is_checks.

  LOOP AT rs_checks-overwrite ASSIGNING FIELD-SYMBOL(<ls_overwrite>).
* Object has been modified locally or will be deleted. Y overwrites (or deletes) the object
    <ls_overwrite>-decision = zif_abapgit_definitions=>c_yes.
  ENDLOOP.

  LOOP AT rs_checks-warning_package ASSIGNING FIELD-SYMBOL(<ls_warning_package>).
* Y or N if object from unexpected package should be overwritten
    <ls_warning_package>-decision = zif_abapgit_definitions=>c_yes.
  ENDLOOP.

  LOOP AT rs_checks-data_loss ASSIGNING FIELD-SYMBOL(<ls_data_loss>).
* Y or N if a change that can lose data (e.g. a table that changes incompatibly) should be applied
    <ls_data_loss>-decision = zif_abapgit_definitions=>c_no.
  ENDLOOP.

  LOOP AT rs_checks-delete_tabl_with_data ASSIGNING FIELD-SYMBOL(<ls_tabl_data>).
* Y or N if a table that still contains data should be deleted
    <ls_tabl_data>-decision = zif_abapgit_definitions=>c_no.
  ENDLOOP.

  IF rs_checks-requirements-met = zif_abapgit_definitions=>c_no.
* code must decide if deserialization should continue or not
    rs_checks-requirements-decision = zif_abapgit_definitions=>c_yes.
  ENDIF.

  IF rs_checks-dependencies-met = zif_abapgit_definitions=>c_no.
* the code must decide whether to continue if APACK dependencies are missing
    rs_checks-dependencies-decision = zif_abapgit_definitions=>c_yes.
  ENDIF.

  IF rs_checks-transport-required = abap_true.
    rs_checks-transport-transport = 'SIDK900000'. "transport request
  ENDIF.

ENDMETHOD.
```

*******************************

## Offline Repository ##

The following tasks are supported for offline repositories only (`li_repo->is_offline( ) = abap_true`).

### Import ZIP ###

Upload a ZIP file from frontend to an offline repository:

```abap
lv_xstr = zcl_abapgit_ui_factory=>get_frontend_services( )->file_upload( lv_file_with_path ).

li_repo->set_files_remote( zcl_abapgit_zip=>load( lv_xstr ) ).
zcl_abapgit_services_repo=>refresh( li_repo->get_key( ) ).
```

### Export ZIP ###

Download a ZIP file of a repository to frontend:

```abap
lv_xstr = zcl_abapgit_zip=>encode_files( li_repo->get_files_local( ) ).

zcl_abapgit_ui_factory=>get_frontend_services( )->file_download(
  iv_path = lv_file_with_path
  iv_xstr = lv_xstr ).
```

*******************************

## Progress Indicator ##

The default progress indicator shows progress in SAP GUI, however, it is possible to inject a custom progress indicator (an implementation of `ZIF_ABAPGIT_PROGRESS`) via `ZCL_ABAPGIT_PROGRESS=>SET_INSTANCE` which can catch the status in non-SAP GUI scenarios.
