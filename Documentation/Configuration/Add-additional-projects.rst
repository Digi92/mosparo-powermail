:navigation-title: Add additional project

.. _add-additional-projects:

================================
Add additional project
================================
mosparo enables you to define multiple independent projects, each with its own settings, rules, and style that can be used across multiple websites or forms.
Before these projects can be selected by editors in TYPO3, they need to be configured.

..  seealso::
    | For more details on how to add additional projects, see the documentation of the base extension "mosparo-form": https://docs.typo3.org/p/denkwerk/mosparo-form/2.0/en-us/Configuration/Add-additional-projects.html

..  seealso::
    For more details on mosparo projects, see the official documentation:
    https://documentation.mosparo.io/docs/usage/projects




.. _add-additional-projects-to-powermail:

Add projects to the project dropdown of powermail fields
========================================================
By default, the "Project" dropdown of the mosparo field only contains the "default" project.
To add your additional projects to the dropdown, add the following to your :file:`page.tsconfig`:

..  code-block:: typoscript
    :caption: EXT:site_package/Configuration/Sets/SitePackage/page.tsconfig

    TCEFORM.tx_powermail_domain_model_field.tx_mosparopowermail_selected_project.addItems {
        EXAMPLE = Example
    }

..  note::
   | Replace "**EXAMPLE**" with the identifier of the project you previously added.
