<body>
<h2 class="groupheader">Documentation of general.py Functions</h2>
<h2 class="memtitle">launch_firefox()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.launch_firefox </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>path</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>profile</em> = <code>None</code>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>url</em> = <code>None</code>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>args</em> = <code>None</code>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Launch the app with optional args for profile, windows, URI, etc.

:param path: Firefox path.
:param profile: Firefox profile.
:param url: URL to be loaded.
:param args: Optional list of arguments.
:return: List of Firefox flags.
</pre> 
</div>
</div>
<h2 class="memtitle">close_firefox()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.close_firefox </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>test</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

</div>
</div>
<h2 class="memtitle">restart_firefox()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.restart_firefox </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>test</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>path</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>profile</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>url</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>args</em> = <code>None</code>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>image</em> = <code>None</code>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Restart the app with optional args for profile.

:param test: current test
:param path: Firefox path.
:param profile: Firefox profile.
:param url: URL to be loaded.
:param args: Optional list of arguments.
:param image: Image checked to confirm that Firefox has successfully restarted.
:return: None.</pre> 
</div>
</div>

<h2 class="memtitle">confirm_firefox_launch()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.confirm_firefox_launch </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>app</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>image</em> = <code>None</code>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Waits for firefox to exist by waiting for the iris logo to be present.

:param app: Instance of FirefoxApp class.
:param image: Pattern to confirm Firefox launch
:return: None.
</pre> 
</div>
</div>

<h2 class="memtitle">confirm_firefox_quit()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.confirm_firefox_quit </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>app</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Waits for Firefox to quit by waiting for the home button to be vanished and for a possible crash report to be
   closed.

:param app: Instance of FirefoxApp class.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_region()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_region </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">For now, just return the Primary Monitor.</pre> 
</div>
</div>
<h2 class="memtitle">navigate_slow()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.navigate_slow </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>url</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Navigates slow, via the location bar, to a given URL.

:param url: The string to type into the location bar.
:return: None.

The function handles typing 'Enter' to complete the action.
</pre> 
</div>
</div>
<h2 class="memtitle">navigate()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.navigate </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>url</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Navigates, via the location bar, to a given URL.

:param url: The string to type into the location bar.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">get_menu_modifier()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_menu_modifier </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Return the menu modifier.</pre> 
</div>
</div>
<h2 class="memtitle">get_main_modifier()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_main_modifier </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Return the main modifier.</pre> 
</div>
</div>
<h2 class="memtitle">copy_to_clipboard()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.copy_to_clipboard </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Return the value copied to clipboard.</pre> 
</div>
</div>
<h2 class="memtitle">change_preference()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.change_preference </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>pref_name</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>value</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Change the value for a specific preference.

:param pref_name: Preference to be changed.
:param value: Preference's value after the change.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">reset_mouse()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.reset_mouse </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Reset mouse position to location (0, 0).</pre> 
</div>
</div>
<h2 class="memtitle">login_site()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.login_site </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>site_name</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Login into a specific site.

:param site_name: Name of the site.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">dont_save_password()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.dont_save_password </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Do not save the password for a login.</pre> 
</div>
</div>
<h2 class="memtitle">click_hamburger_menu_option()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.click_hamburger_menu_option </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>option</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Click on a specific option from the hamburger menu.

:param option: Hamburger menu option to be clicked.
:return: The region created starting from the hamburger menu pattern.
</pre> 
</div>
</div>
<h2 class="memtitle">confirm_close_multiple_tabs()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.confirm_close_multiple_tabs </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Click confirm 'Close all tabs' for warning popup when multiple tabs are opened.</pre> 
</div>
</div>
<h2 class="memtitle">click_auxiliary_window_control()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.click_auxiliary_window_control </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>button</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Click auxiliary window with options: close, minimize, maximize, full_screen, zoom_restore.

:param button: Auxiliary window options.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">click_cancel_button()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.click_cancel_button </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Click cancel button.</pre> 
</div>
</div>
<h2 class="memtitle">close_customize_page()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.close_customize_page </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Close the 'Customize...' page by pressing the 'Done' button.</pre> 
</div>
</div>
<h2 class="memtitle">key_to_one_off_search()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.key_to_one_off_search </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>highlighted_pattern</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>direction</em> = <code>'left'</code>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Iterate through the one of search engines list until the given one is highlighted.

param: highlighted_pattern: The pattern image to search for.
param: direction: direction to key to: right or left (default)
return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">address_crash_reporter()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.address_crash_reporter </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Close the popped up crash reporter.</pre> 
</div>
</div>
<h2 class="memtitle">open_about_firefox()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.open_about_firefox </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Open the 'About Firefox' window.</pre> 
</div>
</div>
<h2 class="memtitle">open_zoom_menu()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.open_zoom_menu </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Open the 'Zoom' menu from the 'View' menu.</pre> 
</div>
</div>
<h2 class="memtitle">repeat_key_down()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.repeat_key_down </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>num</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Repeat DOWN keystroke a given number of times.

:param num: Number of times to repeat DOWN key stroke.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">repeat_key_up()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.repeat_key_up </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>num</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Repeat UP keystroke a given number of times.

:param num: Number of times to repeat UP key stroke.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">select_zoom_menu_option()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.select_zoom_menu_option </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>option_number</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Open the 'Zoom' menu from the 'View' menu and select option.</pre> 
</div>
</div>
<h2 class="memtitle">select_location_bar_option()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.select_location_bar_option </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>option_number</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Select option from the location bar menu.

:param option_number: Option number.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">create_region_from_image()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.create_region_from_image </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>image</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Create region starting from a pattern.

:param image: Pattern used to create a region.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">create_region_for_url_bar()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.create_region_for_url_bar </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Create region for the right side of the url bar.</pre> 
</div>
</div>
<h2 class="memtitle">create_region_for_hamburger_menu()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.create_region_for_hamburger_menu </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Create region for hamburger menu pop up.</pre> 
</div>
</div>
<h2 class="memtitle">restore_window_from_taskbar()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.restore_window_from_taskbar </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>option</em> = <code>None</code></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Restore firefox from taskbar.</pre> 
</div>
</div>
<h2 class="memtitle">open_library_menu()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.open_library_menu </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>option</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Open the Library menu with an option as argument.

:param option: Library menu option.
:return: Custom region created for a more efficient and accurate image pattern search.
</pre> 
</div>
</div>
<h2 class="memtitle">remove_zoom_indicator_from_toolbar()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.remove_zoom_indicator_from_toolbar </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Remove the zoom indicator from toolbar by clicking on the 'Remove from Toolbar' button.</pre> 
</div>
</div>
<h2 class="memtitle">bookmark_options()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.bookmark_options </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>option</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Click a bookmark option after right clicking on a bookmark from the library menu.

:param option: Bookmark option to be clicked.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">access_bookmarking_tools()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.access_bookmarking_tools </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>option</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Access option from 'Bookmarking Tools'.

:param option: Option from 'Bookmarking Tools'.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">write_profile_prefs()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.write_profile_prefs </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>test_case</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Add test case setup prefs.

:param test_case: Instance of BaseTest class.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">create_firefox_args()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.create_firefox_args </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>test_case</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Create a list with firefox arguments.

:param test_case: Instance of BaseTest class.
:return: list of firefox arguments.
</pre> 
</div>
</div>
<h2 class="memtitle">zoom_with_mouse_wheel()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.zoom_with_mouse_wheel </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>nr_of_times</em> = <code>1</code>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>zoom_type</em> = <code>None</code>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Zoom in/Zoom out using the mouse wheel.

:param nr_of_times: Number of times the 'zoom in'/'zoom out' action should take place.
:param zoom_type: Type of the zoom action('zoom in'/'zoom out') intended to be performed.
:return: None.
</pre> 
</div>
</div>
<h2 class="memtitle">wait_for_firefox_restart()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.wait_for_firefox_restart </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Wait for Firefox to restart.</pre> 
</div>
</div>
<h2 class="memtitle">restore_firefox_focus()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.restore_firefox_focus </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Restore Firefox focus by clicking inside the page.</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_version_from_about_config()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_version_from_about_config </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns the Firefox version from 'about:config' page.</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_build_id_from_about_config()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_build_id_from_about_config </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns the Firefox build id from 'about:config' page.</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_channel_from_about_config()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_channel_from_about_config </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns the Firefox channel from 'about:config' page.</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_locale_from_about_config()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_locale_from_about_config </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns the Firefox locale from 'about:config' page.</pre> 
</div>
</div>
<h2 class="memtitle">get_pref_value()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_pref_value </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>pref_name</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns the value of a provided preference from 'about:config' page.

:param pref_name: Preference's name.
:return: Preference's value.
</pre> 
</div>
</div>
<h2 class="memtitle">get_support_info()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_support_info </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns support information as a JSON object from 'about:support' page.</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_info()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_info </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>build_path</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns the application version information as a dict with the help of mozversion library.

:param build_path: Path to the binary for the application or Android APK file.
</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_version()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_version </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>build_path</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns application version string from the dictionary generated by mozversion library.

:param build_path: Path to the binary for the application or Android APK file.
</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_build_id()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_build_id </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>build_path</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns build id string from the dictionary generated by mozversion library.

:param build_path: Path to the binary for the application or Android APK file.
</pre> 
</div>
</div>
<h2 class="memtitle">get_firefox_channel()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_firefox_channel </td>
          <td>(</td>
          <td class="paramtype">&#160;</td>
          <td class="paramname"><em>build_path</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns Firefox channel from application repository.

:param build_path: Path to the binary for the application or Android APK file.
</pre> 
</div>
</div>
<h2 class="memtitle">get_telemetry_info()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">def iris.api.helpers.general.get_telemetry_info </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">
<pre class="fragment">Returns telemetry information as a JSON object from 'about:telemetry' page.</pre> 
</div>
</div>

</div>
</div>
</div><!-- contents -->
<!-- start footer part -->
</body>
</html>
