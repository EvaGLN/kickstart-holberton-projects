<html lang="en" data-dark-theme-enabled="true"><head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- The above 3 meta tags *must* come first in the head; any other head content must come *after* these tags -->
    <meta name="description" content="">
    <meta name="google" content="notranslate">
    <title>Project: RNCP - Préparation non-technique - Méthodologie de la rédaction du projet | Holberton Virtual Campus, France Intranet</title>
      <style data-tippy-stylesheet="">.tippy-box[data-animation=fade][data-state=hidden]{opacity:0}[data-tippy-root]{max-width:calc(100vw - 10px)}.tippy-box{position:relative;background-color:#333;color:#fff;border-radius:4px;font-size:14px;line-height:1.4;white-space:normal;outline:0;transition-property:transform,visibility,opacity}.tippy-box[data-placement^=top]>.tippy-arrow{bottom:0}.tippy-box[data-placement^=top]>.tippy-arrow:before{bottom:-7px;left:0;border-width:8px 8px 0;border-top-color:initial;transform-origin:center top}.tippy-box[data-placement^=bottom]>.tippy-arrow{top:0}.tippy-box[data-placement^=bottom]>.tippy-arrow:before{top:-7px;left:0;border-width:0 8px 8px;border-bottom-color:initial;transform-origin:center bottom}.tippy-box[data-placement^=left]>.tippy-arrow{right:0}.tippy-box[data-placement^=left]>.tippy-arrow:before{border-width:8px 0 8px 8px;border-left-color:initial;right:-7px;transform-origin:center left}.tippy-box[data-placement^=right]>.tippy-arrow{left:0}.tippy-box[data-placement^=right]>.tippy-arrow:before{left:-7px;border-width:8px 8px 8px 0;border-right-color:initial;transform-origin:center right}.tippy-box[data-inertia][data-state=visible]{transition-timing-function:cubic-bezier(.54,1.5,.38,1.11)}.tippy-arrow{width:16px;height:16px;color:#333}.tippy-arrow:before{content:"";position:absolute;border-color:transparent;border-style:solid}.tippy-content{position:relative;padding:5px 9px;z-index:1}</style><link rel="stylesheet" href="https://use.typekit.net/xgz4ilr.css">
      <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/3.5.2/animate.min.css">
      <link rel="stylesheet" href="/assets/application-ba9441cbf7f976aad6e3647bc6bbb7e2670329e3812b97602330327ceb1fcc2b.css" media="all">
      <script type="text/javascript" async="" src="https://www.googletagmanager.com/gtag/js?id=G-E61MDMQF4S&amp;cx=c&amp;_slc=1"></script><script async="" src="//www.google-analytics.com/analytics.js"></script><script src="https://www.gstatic.com/charts/loader.js"></script>
      <meta name="action-cable-url" content="/cable">
      <script src="/assets/application-ce25d5dde99c59ceabd1d4abaf164cc74384ba3d562b048d661323f2304b0d4d.js"></script>
      <link rel="icon" type="image/x-icon" href="/favicon.ico">
      <meta name="csrf-param" content="authenticity_token">
<meta name="csrf-token" content="n3TSY6AC0YTK8U0hg4LjFbZX5uo3oQ6sO5FJFiQMR0mU85dttkvj8aRh_v1wHMhnfNTocFJuFA4XWa7ULpJwcw">
      <link rel="apple-touch-icon" href="/apple-touch-icon.png">
      <!-- Google OAuth -->
        <script src="https://accounts.google.com/gsi/client" async="" defer=""></script>
      <!-- Select2 -->
      <link href="https://cdn.jsdelivr.net/npm/select2@4.1.0-rc.0/dist/css/select2.min.css" rel="stylesheet">
      <script src="https://cdn.jsdelivr.net/npm/select2@4.1.0-rc.0/dist/js/select2.min.js"></script>
      <!-- HTML5 shim and Respond.js for IE8 support of HTML5 elements and media queries -->
      <!--[if lt IE 9]>
        <script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
        <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
      <![endif]-->
      <!-- Store user timezone -->
    <script>
      Cookies.set('timezone', (new Date()).getTimezoneOffset() / -60.0);
      // Store locale and translations for JavaScript components
      window.I18n = window.I18n || {};
      window.I18n.locale = 'en';
      window.I18n.t = function(key, defaultValue) {
        const translations = {"projects.metadata.by":"By","projects.metadata.weight":"Weight","projects.metadata.manual_review_behavior":"Manual review behavior","projects.metadata.synchronous_manual_review":"Synchronous manual review","projects.metadata.synchronous_tooltip":"Synchronous (Interview mode): Student and reviewer need to review the project together.","projects.metadata.asynchronous_manual_review":"Asynchronous manual review","projects.metadata.project_to_be_done_in_teams":"Project to be done in teams of %{count} people","projects.metadata.your_team":"(your team: %{members})","projects.metadata.ongoing_project_started":"Ongoing project - started","projects.metadata.must_end_by":", must end by","projects.metadata.project_will_start":"Project will start","projects.metadata.ongoing_second_chance":"Ongoing second chance project - started","projects.metadata.project_over":"Project over - took place from","projects.metadata.to":"to","projects.metadata.you_are_done_with":"- you're done with","projects.metadata.of_tasks":"% of tasks.","projects.metadata.was_released_at":"was released at","projects.metadata.will_be_released_at":"will be released at","projects.metadata.manual_qa_review_done":"Manual QA review was done by","projects.metadata.on":"\u003cspan class=\"translation_missing\" title=\"translation missing: en.projects.metadata.on\"\u003eOn\u003c/span\u003e","projects.metadata.manual_qa_review_must_be_done":"Manual QA review must be done","projects.metadata.request_when_done":"(request it when you are done with the project)","projects.metadata.synchronous_manual_review_note":"Synchronous manual review:","projects.metadata.you_and_reviewer_together":"you and the reviewer need to review the project together","projects.metadata.auto_review_launched_deadline":"An auto review will be launched at the deadline","projects.review.please_review_all_manual_checks":"Please review all the","projects.review.manual_checks":"manual checks","projects.review.before_launch":"before you launch the project review.","projects.review.please_review_all_tasks":"Please review","projects.review.all_the_tasks":"all the tasks","projects.review.before_peer_review":"before you start the peer review.","projects.review.processing_wait":"Processing... Please wait...","projects.review.go_to_home":"Go to home","projects.review.reviewing_all_tasks":"Reviewing all the tasks","projects.review.review_all_tasks":"Review all the tasks","projects.review.preparing_manual_review":"Preparing your manual review","projects.review.ready_for_review":"Ready for my review","projects.review.open_next_project":"Open the next project","projects.review.skip_project":"Skip this project","projects.review.connect_with_peers":"Connect with","projects.review.one_of_your_peers":"one of your peers","projects.review.now_to_review":"now to review your work together.","projects.review.contact_one_of_peers":"Contact one of your peers","projects.review.manual_qa_review_was_done_by":"Manual QA review was done by","projects.review.manual_qa_review_must_be_done":"Manual QA review must be done","projects.review.request_when_done_project":"(request it when you are done with the project)","projects.review.synchronous_manual_review_note":"Synchronous manual review:","projects.review.you_and_reviewer_together":"you and the reviewer need to review the project together","projects.review.auto_review_launched_deadline":"An auto review will be launched at the deadline","sandboxes.section_containers_heading":"Sandboxes","sandboxes.section_containers_subtitle":"Spin up Linux environments, open a web terminal, and run your projects in isolation.","sandboxes.section_containers_empty_hint":"Create a new sandbox to get started. Pick an image from the panel on the right.","sandboxes.my_ssh_keys":"My SSH Keys","sandboxes.section_ssh_subtitle":"Add the public keys that are authorized on your sandboxes for SSH access.","sandboxes.section_vpn_heading":"VPN","sandboxes.section_vpn_subtitle":"One OpenVPN profile per region. Download and import it into your VPN client.","sandboxes.no_ssh_keys_yet":"No SSH keys yet!","sandboxes.no_ssh_keys_hint":"Add an SSH key to connect to your sandboxes via SSH.","sandboxes.add_ssh_key":"Add SSH key","sandboxes.ssh_key_title_placeholder":"Title (e.g. My laptop)","sandboxes.ssh_key_placeholder":"Paste your SSH public key (ssh-rsa, ssh-ed25519, or ecdsa-sha2-...)","sandboxes.adding":"Adding...","sandboxes.cancel":"Cancel","sandboxes.delete_ssh_key":"Delete SSH key","sandboxes.ssh_key_invalid_format":"Key must start with ssh-rsa, ssh-ed25519, or ecdsa-sha2-","sandboxes.ssh_key_add_error":"Failed to add SSH key","sandboxes.ssh_key_delete_error":"Failed to delete SSH key","sandboxes.no_vpn_yet":"No VPN configurations yet!","sandboxes.no_vpn_hint":"Create a VPN configuration per region to connect to COD networks.","sandboxes.add_vpn":"Create VPN configuration","sandboxes.delete_vpn":"Delete VPN configuration","sandboxes.download_vpn":"Download configuration","sandboxes.vpn_region_label":"Region","sandboxes.vpn_select_region":"Choose a region","sandboxes.vpn_creating":"Creating...","sandboxes.vpn_create_error":"Failed to create VPN configuration","sandboxes.vpn_delete_error":"Failed to delete VPN configuration","sandboxes.vpn_download_error":"Failed to download VPN configuration","sandboxes.vpn_all_regions":"You already have a VPN configuration in every available region.","sandboxes.vpn_created_label":"Created","sandboxes.vpn_expires_label":"Expires","sandboxes.error_fetching":"Error while fetching sandboxes. Try again later.","sandboxes.error_creating":"Error while creating the sandbox. Try again later.","sandboxes.creating_sandbox":"Creating sandbox","sandboxes.loading":"Loading...","sandboxes.new_sandbox":"New sandbox","sandboxes.no_sandboxes_yet":"No sandboxes yet!","sandboxes.minutes_remaining":"minutes remaining","sandboxes.add_more_time":"Add more time","sandboxes.delete_sandbox":"Delete sandbox","sandboxes.generating_ssh_config":"Generating ssh config...","sandboxes.status_pending":"PENDING","sandboxes.status_running":"RUNNING","sandboxes.status_creating":"CREATING","sandboxes.status_destroying":"DESTROYING","sandboxes.ttyd_explanation":"This button opens a web-based terminal in a new tab, giving you direct command-line access to your sandbox.","sandboxes.ttyd_usage":"You can use this terminal just like a regular terminal: run commands, edit files, compile code, etc.","sandboxes.ttyd_safari_warning":"⚠️ Warning: This web terminal does not work in Safari. Please use Chrome, Firefox, or Edge instead.","sandboxes.ttyd_tooltip":"Open web terminal in a new tab","sandboxes.ttyd_tooltip_safari":"This web terminal does not work in Safari. Use Chrome, Firefox, or Edge instead.","sandboxes.web_terminal":"Web terminal","sandboxes.http_port_80_explanation":"This button opens a new tab in your browser to port 80 of the sandbox.","sandboxes.http_port_80_no_service":"By default, no service is listening on this port, so if you want to test your website for example, you need to start a web server first.","sandboxes.http_port_80_examples":"Examples:","sandboxes.http_port_80_python":"Using Python","sandboxes.http_port_80_nginx":"Or install and start nginx","sandboxes.network_informations":"Network information","sandboxes.network_hostname":"Hostname","sandboxes.network_local_ip":"Local IP","common.help":"Help","projects.score_mandatory_tasks":"Score Mandatory Tasks","projects.score_advanced_tasks":"Score Advanced Tasks","projects.advanced":"Advanced","projects.advanced_abbr":"Advan.","projects.quiz.hide_quiz":"(Hide quiz)","projects.quiz.show_quiz":"(Show quiz)","projects.review.score":"Score","projects.review.congratulations_made_it":"Congratulations! You made it!","projects.review.still_tasks_to_work_on":"Still some tasks to work on!","projects.review.good_job_can_grab_points":"Good job! You can still grab some points!","projects.show.my_peers":"My peers:","projects.show.from_other_cohorts":"From other cohorts:","projects.show.load_from_other_cohorts":"Load from other cohorts","tasks.please_enter_answer_before_correction":"Please enter your answer before running the correction.","tasks.enter_your_text_here":"Enter your text here...","tasks.task_text_load_failed_placeholder":"Failed to load content. You can still enter new text.","tasks.checks_completed":"Checks completed","tasks.congratulations":"Congratulations!","tasks.all_tests_passed_success":"All tests passed successfully!","tasks.ready_for_next_mission":"You are ready for your next mission!","tasks.some_checks_failing":"Some checks are failing. Make sure you fix them before starting a new review","tasks.you_got_this":"You got this!","tasks.result":"Result:","tasks.close":"Close","tasks.requirement":"Requirement","tasks.correct_output_of_code":"Correct output of your code","tasks.efficiency":"Efficiency","tasks.correct_answer":"Correct answer:","tasks.correct_answer_short":"Correct answer","tasks.success":"success","tasks.fail":"fail","tasks.skipped_previous_check_failed":"Skipped - previous check failed","tasks.skipped_previous_check_failed_prefix":"Skipped - previous check failed - ","tasks.resetting_quiz":"Resetting quiz...","tasks.generating_quiz":"Generating quiz...","tasks.live_coding_fullscreen":"Full screen","tasks.live_coding_exit_fullscreen":"Exit full screen","tasks.live_coding_saving":"Saving…","tasks.live_coding_running":"Running…","tasks.live_coding_resize_panes":"Resize editor and console panes","tasks.live_coding_preview":"Preview","tasks.live_coding_preview_refresh":"Refresh","tasks.live_coding_preview_unavailable":"Preview unavailable.","tasks.live_coding_resetting":"Resetting…","tasks.live_coding_reset_confirm":"Reset all files to the starter templates? Unsaved changes will be lost.","tasks.live_coding_save_failed":"Save failed","tasks.live_coding_reset_failed":"Reset failed","tasks.live_coding_run_failed":"Run failed.","tasks.live_coding_run_timeout":"Timed out waiting for checker result.","tasks.live_coding_run_status_error":"Could not load run status.","tasks.live_coding_run_connection_lost":"Lost connection while waiting for checker result.","tasks.live_coding_editor_unavailable":"Editor unavailable","tasks.live_coding_run_command_missing":"Run command is not configured for this task.","tasks.live_coding_empty_output":"(empty)","tasks.live_coding_task_position":"Task %{position}","tasks.correction_request":"correction request","tasks.correction_requests":"correction requests","reefineries.student_interview.show":"show","reefineries.student_interview.hide":"hide","reefineries.student_interview.keep_holding":"Keep holding...","reefineries.student_interview.confirm":"Are you sure?","reefineries.student_interview.time_left":"Time Left:","reefineries.student_interview.hour":"hour","reefineries.student_interview.hours":"hours","reefineries.student_interview.minute":"minute","reefineries.student_interview.minutes":"minutes","reefineries.student_interview.current_progress":"Current progress:","reefineries.student_interview.duration":"Duration:","reefineries.student_interview.need_more_context":"Need more context? access to the project","reefineries.student_interview.instructions":"Instructions:","reefineries.student_interview.submit":"Submit"};
        return translations[key] || defaultValue || key;
      };
    </script>
      <!-- Prevent flash of white in dark mode -->
    <script>
      (function() {
        // Simple cookie reader that doesn't depend on external libraries
        function getCookie(name) {
          var value = "; " + document.cookie;
          var parts = value.split("; " + name + "=");
          if (parts.length === 2) return parts.pop().split(";").shift();
          return null;
        }
        
        // Check if dark mode is enabled via cookie preference
        var darkModeEnabled = false;
        
        // Check cookie preference first (user override)
        var cookieValue = getCookie('dark_mode_enabled');
        if (cookieValue === 'true') {
          darkModeEnabled = true;
        } else if (cookieValue === 'false') {
          darkModeEnabled = false;
        } else {
          // If no cookie preference, default to disabled (user can toggle it on)
          darkModeEnabled = false;
        }
        
        // Apply dark mode immediately if enabled
        if (darkModeEnabled) {
          document.documentElement.classList.add('dark-mode');
          // Also add to body when it exists (for immediate effect)
          if (document.body) {
            document.body.classList.add('dark-mode');
          } else {
            // If body doesn't exist yet, wait for it
            var observer = new MutationObserver(function(mutations) {
              if (document.body) {
                document.body.classList.add('dark-mode');
                observer.disconnect();
              }
            });
            observer.observe(document.documentElement, { childList: true });
          }
        }
      })();
    </script>
      <!-- ChatBot -->
        <link rel="stylesheet" href="https://clippy.hbtn.io/static/client/css/all.min.css">
        <script src="https://clippy.hbtn.io/static/client/js/all.min.js"></script>
      <!-- intro.js for interactive onboarding -->
        <script src="https://unpkg.com/intro.js/minified/intro.min.js"></script>
        <link rel="stylesheet" href="https://unpkg.com/intro.js/minified/introjs.min.css" media="screen">
      <!-- Microsoft Entra ID (MSAL) — load before webpack pack that initializes sign-in -->
      <!-- React -->
      <script src="/packs/js/application-5644b335302142d1d289.js"></script>
      <link rel="stylesheet" href="/packs/css/application-67dc439c.css" media="screen">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
      <!-- Highlight.js for syntax highlighting -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/default.min.css">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/python.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/javascript.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/ruby.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/bash.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/shell.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/json.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/xml.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/css.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/sql.min.js"></script>
  <!-- KaTeX for math rendering -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
  <script defer="" src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
  <script defer="" src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js"></script>
  <script>
    // Initialize highlight.js and KaTeX on page load and for dynamically added content
    function initializeHighlightAndMath() {
      // Highlight code blocks
      if (typeof hljs !== 'undefined') {
        document.querySelectorAll('pre code').forEach(function(block) {
          // Skip if already highlighted to avoid warnings
          if (!block.dataset.highlighted) {
            hljs.highlightElement(block);
          }
        });
      }
      
      // Render math expressions with KaTeX
      if (typeof katex !== 'undefined') {
        document.querySelectorAll('.katex-inline, .katex-display').forEach(function(element) {
          var mathContent = element.getAttribute('data-math');
          if (mathContent && !element.hasAttribute('data-rendered')) {
            try {
              if (element.classList.contains('katex-display')) {
                katex.render(mathContent, element, { displayMode: true, throwOnError: false });
              } else {
                katex.render(mathContent, element, { displayMode: false, throwOnError: false });
              }
              element.setAttribute('data-rendered', 'true');
            } catch (e) {
              console.error('KaTeX rendering error:', e, 'Content:', mathContent);
            }
          }
        });
      }
    }
    
    document.addEventListener('DOMContentLoaded', initializeHighlightAndMath);
    
    // Also initialize when content is dynamically added (e.g., collapsed sections, tabs)
    if (typeof jQuery !== 'undefined') {
      jQuery(document).on('shown.bs.collapse shown.bs.tab', function() {
        setTimeout(initializeHighlightAndMath, 100);
      });
    }
  </script>

  <style id="googleidentityservice_button_styles">.qJTHM{-moz-user-select:none;-webkit-user-select:none;-ms-user-select:none;color:#202124;direction:ltr;-webkit-touch-callout:none;font-family:Roboto-Regular,arial,sans-serif;-webkit-font-smoothing:antialiased;font-weight:400;margin:0;overflow:hidden;-webkit-text-size-adjust:100%}.ynRLnc{left:-9999px;position:absolute;top:-9999px}.L6cTce{display:none}.bltWBb{overflow-wrap:break-word;word-break:break-word}.hSRGPd{color:#1a73e8;cursor:pointer;font-weight:500;text-decoration:none}.Bz112c-W3lGp{height:16px;width:16px}.Bz112c-E3DyYd{height:20px;width:20px}.Bz112c-r9oPif{height:24px;width:24px}.Bz112c-u2z5K{height:36px;width:36px}.Bz112c-uaxL4e{border-radius:10px}.LgbsSe-Bz112c{display:block}.S9gUrf-YoZ4jf{border:none;margin:0;padding:0}.S9gUrf-YoZ4jf *{border:none;margin:0;padding:0}.fFW7wc-ibnC6b>.aZ2wEe>div{border-color:#4285f4}.P1ekSe-ZMv3u{transition:height .2s linear}.P1ekSe-ZMv3u>div:first-child{background-color:#1a73e8!important;transition:width .3s linear}.P1ekSe-ZMv3u>div:nth-child(2){background-image:linear-gradient(90deg,rgba(255,255,255,.7),rgba(255,255,255,.7)),linear-gradient(90deg,#1a73e8,#1a73e8)!important}.P1ekSe-ZMv3u>div:nth-child(3){background-image:linear-gradient(90deg,rgba(255,255,255,.7),rgba(255,255,255,.7)),linear-gradient(90deg,#1a73e8,#1a73e8)!important}.haAclf{display:inline-block}.nsm7Bb-HzV7m-LgbsSe{border-radius:4px;box-sizing:border-box;transition:background-color .218s,border-color .218s;-moz-user-select:none;-webkit-user-select:none;-ms-user-select:none;-webkit-appearance:none;background-color:#fff;background-image:none;border:1px solid #dadce0;color:#3c4043;cursor:pointer;font-family:Google Sans,arial,sans-serif;font-size:.875rem;height:40px;letter-spacing:.25px;outline:none;overflow:hidden;padding:0 12px;position:relative;text-align:center;vertical-align:middle;white-space:nowrap;width:auto}.nsm7Bb-HzV7m-LgbsSe.TzA9Ye-LgbsSe{font-size:14px}@media screen and (-ms-high-contrast:active){.nsm7Bb-HzV7m-LgbsSe{border:2px solid windowText;color:windowText}}@media screen and (preferes-contrast:more){.nsm7Bb-HzV7m-LgbsSe{color:#000}}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe{font-size:.875rem;height:32px;letter-spacing:.25px;padding:0 10px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe.TzA9Ye-LgbsSe{font-size:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe{font-size:.6875rem;height:20px;letter-spacing:.3px;padding:0 8px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe.TzA9Ye-LgbsSe{font-size:11px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe{padding:0;width:40px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.pSzOP-SxQuSe{width:32px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.purZT-SxQuSe{width:20px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK{border-radius:20px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK.pSzOP-SxQuSe{border-radius:16px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK.purZT-SxQuSe{border-radius:10px}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc{border:1px solid #8e918f;background-color:#131314;color:#e3e3e3}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc{border:none;color:#fff}.nsm7Bb-HzV7m-LgbsSe.MFS4be-v3pZbf-Ia7Qfc{background-color:#1a73e8}.nsm7Bb-HzV7m-LgbsSe.MFS4be-JaPV2b-Ia7Qfc{background-color:#202124;color:#e8eaed}@media screen and (prefers-contrast:more){.nsm7Bb-HzV7m-LgbsSe.MFS4be-JaPV2b-Ia7Qfc{color:#fff}}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:18px;margin-right:8px;min-width:18px;width:18px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:14px;min-width:14px;width:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:10px;min-width:10px;width:10px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin-left:8px;margin-right:-4px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin:0;padding:10px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{padding:8px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{padding:4px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-top-left-radius:3px;border-bottom-left-radius:3px;display:flex;justify-content:center;align-items:center;background-color:#fff;height:36px;margin-left:-10px;margin-right:12px;min-width:36px;width:36px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf .nsm7Bb-HzV7m-LgbsSe-Bz112c,.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin:0;padding:0}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{height:28px;margin-left:-8px;margin-right:10px;min-width:28px;width:28px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{height:16px;margin-left:-6px;margin-right:8px;min-width:16px;width:16px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:3px;margin-left:2px;margin-right:0;padding:0}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:18px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:8px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-bN97Pc-sM5MNb{display:flex;align-items:center;flex-direction:row;justify-content:space-between;flex-wrap:nowrap;height:100%;position:relative;width:100%}.nsm7Bb-HzV7m-LgbsSe .oXtfBe-l4eHX{justify-content:center}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-BPrWId{flex-grow:1;font-family:Google Sans,arial,sans-serif;font-weight:500;overflow:hidden;text-overflow:ellipsis;vertical-align:top}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-BPrWId{font-weight:300}.nsm7Bb-HzV7m-LgbsSe .oXtfBe-l4eHX .nsm7Bb-HzV7m-LgbsSe-BPrWId{flex-grow:0}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-MJoBVe{transition:background-color .218s;bottom:0;left:0;position:absolute;right:0;top:0}.nsm7Bb-HzV7m-LgbsSe:focus,.nsm7Bb-HzV7m-LgbsSe:hover{box-shadow:none;border-color:rgb(210,227,252);outline:none}.nsm7Bb-HzV7m-LgbsSe:focus-within{outline:2px solid #00639b;border-color:transparent}.nsm7Bb-HzV7m-LgbsSe:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(66,133,244,.08)}.nsm7Bb-HzV7m-LgbsSe:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(66,133,244,.1)}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.08)}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.12)}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.24)}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.32)}.nsm7Bb-HzV7m-LgbsSe .n1UuX-DkfjY{border-radius:50%;display:flex;height:20px;margin-left:-4px;margin-right:8px;min-width:20px;width:20px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId{font-family:Roboto;font-size:12px;text-align:left}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff .fmcmS,.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .ssJRIf{overflow:hidden;text-overflow:ellipsis}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{display:flex;align-items:center;color:#5f6368;fill:#5f6368;font-size:11px;font-weight:400}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.i5vt6e-to915-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#c4c7c5;fill:#c4c7c5}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.MFS4be-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#e8eaed;fill:#e8eaed}@media screen and (prefers-contrast:more){.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff,.nsm7Bb-HzV7m-LgbsSe.jVeSEe.MFS4be-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#000;fill:#000}}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff .Bz112c{height:18px;margin:-3px -3px -3px 2px;min-width:18px;width:18px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-top-left-radius:0;border-bottom-left-radius:0;border-top-right-radius:3px;border-bottom-right-radius:3px;margin-left:12px;margin-right:-10px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:18px}.L5Fo6c-sM5MNb{border:0;display:block;left:0;position:relative;top:0}.L5Fo6c-bF1uUb{border-radius:4px;bottom:0;cursor:pointer;left:0;position:absolute;right:0;top:0}.L5Fo6c-bF1uUb:focus{border:none;outline:none}sentinel{}</style></head>
  <body class="signed_in env_production notranslate" translate="no" data-theme-suffix="" data-checker-special-theme="">
      <input type="hidden" id="hbtn-slack-url" value="https://holberton-school-org.slack.com">
      <nav class="navbar navbar-default navbar-fixed-top topbar visible-xs">
  <div class="navbar-header">
    <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar-mobile" aria-expanded="false">
      <span class="sr-only">Toggle navigation</span>
      <span class="icon-bar"></span>
      <span class="icon-bar"></span>
      <span class="icon-bar"></span>
    </button>

    <a class="navbar-brand" href="/">
      <div class="logo"></div>
</a>  </div>

  <div class="collapse navbar-collapse navigation" id="navbar-mobile">
    <ul class="nav navbar-nav">
      


      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Calendar">
        <a href="/calendar">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-calendar "></i>
          </div>
          <div class="visible-xs">Calendar</div>
</a>      </li>
    <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-current-projects-item" data-original-title="Projects">
      <a href="/projects/current">
        <div class="icon">
          <i aria-hidden="true" class="fa fa-code-fork "></i>
        </div>
        <div class="visible-xs">Projects</div>
</a>    </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="My reports">
        <a href="/users/my_reports">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-sticky-note-o "></i>
          </div>
          <div class="visible-xs">My reports</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="QA Reviews I can make">
        <a href="/corrections/to_review">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-check "></i>
          </div>
          <div class="visible-xs">QA Reviews I can make</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Evaluation quizzes">
        <a href="/dashboards/my_current_evaluation_quizzes">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-question "></i>
          </div>
          <div class="visible-xs">Evaluation quizzes</div>
</a>      </li>

    <hr title="My resources">

    <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-concepts-item" data-original-title="Concepts">
      <a href="/concepts">
        <div class="icon">
          <i aria-hidden="true" class="fa fa-file-text "></i>
        </div>
        <div class="visible-xs">Concepts</div>
</a>    </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-dashboards-my-containers" data-original-title="Sandboxes">
        <a href="/user_sandboxes">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-terminal "></i>
          </div>
          <div class="visible-xs">Sandboxes</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Tools">
        <a href="/dashboards/my_tools">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-wrench "></i>
          </div>
          <div class="visible-xs">Tools</div>
</a>      </li>

      <hr title="My campus">

        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Peers">
          <a href="/users/peers">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-users "></i>
            </div>
            <div class="visible-xs">Peers</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Captain's Logs">
          <a href="/dashboards/my_captain_log">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-book "></i>
            </div>
            <div class="visible-xs">Captain's Logs</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Officers">
          <a href="/dashboards/my_officers">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-building "></i>
            </div>
            <div class="visible-xs">Officers</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Speakers of the Day">
          <a href="/dashboards/my_speakers_of_the_day">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-microphone "></i>
            </div>
            <div class="visible-xs">Speakers of the Day</div>
</a>        </li>


<hr class="visible-xs">

<li>
    <div data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Discord">
      <a href="/auth/discord">
        <div class="image discord">
          <div class="inner"></div>
        </div>
        <div class="visible-xs">Discord</div>
</a>    </div>

    <div data-container="body" data-placement="right" data-toggle="modal" data-target="#search-modal" title="Search">
      <a href="#">
          <div class="icon" data-toggle="tooltip" data-placement="right" data-container="body" title="" data-original-title="Search">
            <i aria-hidden="true" class="fa fa-search "></i>
          </div>
        <div class="visible-xs">Search</div>
</a>    </div>


    <div id="dark-mode-toggle" data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Dark mode">
      <a href="#" onclick="event.preventDefault(); toggleDarkMode(); return false;">
        <div class="icon" id="dark-mode-icon">
          <i aria-hidden="true" class="fa fa-moon-o"></i>
        </div>
        <div class="visible-xs">Dark mode</div>
      </a>
    </div>


    <div data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="My Profile">
      <a href="/users/my_profile">
          <div class="image ">
            <div class="inner" style="background-image: url('https://s3.eu-west-3.amazonaws.com/hbtn.intranet/users/photos/000/014/651/thumb/20260606_150305_square.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=AKIA4MYA5JM5DUTZGMZG%2F20261217%2Feu-west-3%2Fs3%2Faws4_request&amp;X-Amz-Date=20261217T081134Z&amp;X-Amz-Expires=600&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=0aff78ac338f66494d38cd32106ecb3955f164c7f1e458573321d0e7c412831d')"></div>
          </div>

        <div class="visible-xs">My Profile</div>
</a>    </div>
</li>


    </ul>
  </div>
</nav>

      <div class="hidden-xs navigation sidebar">
  <a class="logo-container" id="logo-container" data-container="body" data-placement="right" data-toggle="tooltip" title="" href="/" data-original-title="Home">
    <div class="logo"></div>
</a>
  <ul>
    


      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Calendar">
        <a href="/calendar">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-calendar "></i>
          </div>
          <div class="visible-xs">Calendar</div>
</a>      </li>
    <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-current-projects-item" data-original-title="Projects">
      <a href="/projects/current">
        <div class="icon">
          <i aria-hidden="true" class="fa fa-code-fork "></i>
        </div>
        <div class="visible-xs">Projects</div>
</a>    </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="My reports">
        <a href="/users/my_reports">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-sticky-note-o "></i>
          </div>
          <div class="visible-xs">My reports</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="QA Reviews I can make">
        <a href="/corrections/to_review">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-check "></i>
          </div>
          <div class="visible-xs">QA Reviews I can make</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Evaluation quizzes">
        <a href="/dashboards/my_current_evaluation_quizzes">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-question "></i>
          </div>
          <div class="visible-xs">Evaluation quizzes</div>
</a>      </li>

    <hr title="My resources">

    <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-concepts-item" data-original-title="Concepts">
      <a href="/concepts">
        <div class="icon">
          <i aria-hidden="true" class="fa fa-file-text "></i>
        </div>
        <div class="visible-xs">Concepts</div>
</a>    </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-dashboards-my-containers" data-original-title="Sandboxes">
        <a href="/user_sandboxes">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-terminal "></i>
          </div>
          <div class="visible-xs">Sandboxes</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Tools">
        <a href="/dashboards/my_tools">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-wrench "></i>
          </div>
          <div class="visible-xs">Tools</div>
</a>      </li>

      <hr title="My campus">

        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Peers">
          <a href="/users/peers">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-users "></i>
            </div>
            <div class="visible-xs">Peers</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Captain's Logs">
          <a href="/dashboards/my_captain_log">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-book "></i>
            </div>
            <div class="visible-xs">Captain's Logs</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Officers">
          <a href="/dashboards/my_officers">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-building "></i>
            </div>
            <div class="visible-xs">Officers</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Speakers of the Day">
          <a href="/dashboards/my_speakers_of_the_day">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-microphone "></i>
            </div>
            <div class="visible-xs">Speakers of the Day</div>
</a>        </li>


<hr class="visible-xs">

<li>
    <div data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Discord">
      <a href="/auth/discord">
        <div class="image discord">
          <div class="inner"></div>
        </div>
        <div class="visible-xs">Discord</div>
</a>    </div>

    <div data-container="body" data-placement="right" data-toggle="modal" data-target="#search-modal" title="Search">
      <a href="#">
          <div class="icon" data-toggle="tooltip" data-placement="right" data-container="body" title="" data-original-title="Search">
            <i aria-hidden="true" class="fa fa-search "></i>
          </div>
        <div class="visible-xs">Search</div>
</a>    </div>


    <div id="dark-mode-toggle" data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Dark mode">
      <a href="#" onclick="event.preventDefault(); toggleDarkMode(); return false;">
        <div class="icon" id="dark-mode-icon">
          <i aria-hidden="true" class="fa fa-moon-o "></i>
        </div>
        <div class="visible-xs">Dark mode</div>
      </a>
    </div>


    <div data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="My Profile">
      <a href="/users/my_profile">
          <div class="image ">
            <div class="inner" style="background-image: url('https://s3.eu-west-3.amazonaws.com/hbtn.intranet/users/photos/000/014/651/thumb/20260606_150305_square.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=AKIA4MYA5JM5DUTZGMZG%2F20261217%2Feu-west-3%2Fs3%2Faws4_request&amp;X-Amz-Date=20261217T081134Z&amp;X-Amz-Expires=600&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=0aff78ac338f66494d38cd32106ecb3955f164c7f1e458573321d0e7c412831d')"></div>
          </div>

        <div class="visible-xs">My Profile</div>
</a>    </div>
</li>


  </ul>
</div>

    <main>
      <div id="layout-bars">
        
        
        
      </div>
      <article class="">
        

<div class="project row container-max" id="project-show-container" data-integrity-initialized="1">


    <div class="sm-gap">
    <div data-react-class="projects/ProjectHeader" data-react-props="{&quot;metadata&quot;:{&quot;level&quot;:&quot;Master&quot;,&quot;author&quot;:&quot;Houssem Eddine Ben Khalifa, Charlotte Pichereau&quot;,&quot;weight&quot;:1,&quot;migrated_to_sasheck&quot;:true,&quot;correction&quot;:{&quot;released&quot;:true,&quot;requires_manual_correction&quot;:true}},&quot;project&quot;:{&quot;completion&quot;:0.0,&quot;id&quot;:3384,&quot;index&quot;:0,&quot;isAccessible&quot;:true,&quot;isOptional&quot;:false,&quot;imagePath&quot;:&quot;/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png&quot;,&quot;name&quot;:&quot;RNCP - Préparation non-technique - Méthodologie de la rédaction du projet&quot;,&quot;score&quot;:{&quot;mandatory&quot;:0.0,&quot;optional&quot;:0.0},&quot;tasksCount&quot;:0,&quot;correctionType&quot;:&quot;only_manual&quot;},&quot;showMetadata&quot;:true,&quot;slackLink&quot;:null,&quot;tags&quot;:[{&quot;id&quot;:8,&quot;value&quot;:&quot;RNCP&quot;,&quot;author_id&quot;:5950,&quot;created_at&quot;:&quot;2024-10-04T11:20:38.000Z&quot;,&quot;updated_at&quot;:&quot;2024-10-04T11:20:38.000Z&quot;}],&quot;videoRoomLink&quot;:null}" data-react-cache-id="projects/ProjectHeader-0"><div class="panel panel-tile project-header"><div class="panel-body" style="align-items: center; display: flex;"><div class="pathway" style="padding: 16px;"><div class="project-circle project-circle-on-tile" style="border-radius: 100%; height: 150px; margin: auto; padding: 5px; width: 150px;"><div data-test-id="CircularProgressbarWithChildren"><div style="position: relative; width: 100%; height: 100%;"><svg class="CircularProgressbar " viewBox="0 0 100 100" data-test-id="CircularProgressbar" style="height: 140px; vertical-align: middle; width: 140px;"><path class="CircularProgressbar-trail" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 0px;"></path><path class="CircularProgressbar-path" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 304.734px;"></path></svg><div data-test-id="CircularProgressbarWithChildren__children" style="position: absolute; width: 100%; height: 100%; margin-top: -100%; display: flex; flex-direction: column; justify-content: center; align-items: center;"><div class="position-relative"><div class="align-items-center d-flex justify-content-center project-circle-body active" style="border-radius: 100%; height: 124px; width: 124px;"><img alt="Project badge" src="/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png" width="60%"></div><div class="p-1 position-absolute project-circle-score text-center" style="border-radius: 10px; width: auto; max-width: 100%; min-width: 120px; left: 50%; transform: translateX(-50%);"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Score Mandatory Tasks"><span class="d-block">0%</span></span></div></div></div></div></div></div></div><div class="project-info" style="flex-basis: 100%; margin: 16px;"><h1 style="margin: 0px;">RNCP - Préparation non-technique - Méthodologie de la rédaction du projet</h1><div class="align-items-center d-flex flex-wrap gap-3 my-2"><span class="label label-primary" style="font-size: 14px;">RNCP</span></div><ul class="list-group metadata" id="project-metadata"><li class="list-group-item"><i aria-hidden="true" class="fa fa-level-up fa-fw"></i> Master</li><li class="list-group-item"><i aria-hidden="true" class="fa fa-user fa-fw"></i> By: Houssem Eddine Ben Khalifa, Charlotte Pichereau</li><li class="list-group-item"><i aria-hidden="true" class="fa fa-cog fa-fw"></i> Weight: 1</li><li class="list-group-item"><i aria-hidden="true" class="fa fa-check-square fa-fw"></i> <strong>Manual QA review must be done</strong> (request it when you are done with the project)</li></ul></div></div></div></div>
  </div>


    

  <div id="project_id" class="d-none" data-project-id="3384"></div>


    <div>
      <ul class="nav nav-pills nav-justified" role="tablist">
          <li class="active"><a href="#description" role="tab" data-toggle="tab">Description</a></li>
          <li class=""><a href="#quiz" role="tab" data-toggle="tab">Quiz</a></li>
      </ul>
      <div class="tab-content mt-4">
        <div role="tabpanel" class="tab-pane active" id="description">
          <div class="panel panel-default position-relative" id="project-description">
  <div class="panel-body text-justify">
    <div class="project-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="project-markdown-data">"# RNCP - Méthodologie de la rédaction du projet\r\n\u003cbr\u003e\r\n\r\n#### Clarification\r\n* Ce projet constitue le deuxième point de préparation non-technique pour le RNCP 5 ou le RNCP 6.\r\n* **IMPORTANT**\r\n\t* **Pour le dossier (le rapport) de titre RNCP 5 le nombre de pages hors page de garde, sommaire et annexes doit être entre 30 et 50 pages.**\r\n\t* **Pour le dossier (le rapport) de titre RNCP 6 le nombre de pages hors page de garde, sommaire et annexes doit être entre 40 et 60 pages.**\r\n\r\n\u003cbr\u003e\r\n\r\n#### Termes à savoir\r\n* **DWWM** : Développeur Web et Web Mobile (RNCP 5)\r\n* **CDA** : Concepteur Développeur d'Application (RNCP 6)\r\n* **REAC** : Référenciel Emploi Activités Compétences\r\n* **REV** : Référenciel D'EValuation\r\n\r\n\u003cbr\u003e\r\n\r\n#### Ressources\r\n\r\n\u003cbr\u003e\r\n\r\n##### Documents RNCP 5 et 6\r\n* [Vidéo - RNCP - Méthodologie de la rédaction](/rltoken/dDma3Va_cG9KdhJC6Lsxuw)\r\n* Cette vidéo est méthodologique, elle explique comment réaliser, méthodologiquement, un dossier de projet. Ces points sont semblables entre le RNCP 5 et le RNCP 6, le plan à utiliser est indiqué dans chacun des référentiels d'évaluation des titres.\r\n* [Présentation - RNCP - Méthodologie de la rédaction](/rltoken/bZ6MYNRsOpPYIvGduocH5Q)\r\n* [Présentation Jury RNCP](/rltoken/1JgKh1WzgmQL51dB2cmPCQ)\r\n\r\n\u003cbr\u003e\r\n\r\n##### Documents pour RNCP 5\r\n* [REV2 DWWM V04 - RNCP 5 - PDF](/rltoken/rWNmGwbC-Sw9yqpm45gNig)\r\n* [REAC DWWM V04 - RNCP 5 - PDF](/rltoken/rNNA7GZOlPRyWzCeutSYzA)\r\n* [Cahier des charges - projet en formation](/rltoken/XLy08i_q6Wr02BS3j3xFwg)\r\n* [Cahier des charges - projet en entreprise](/rltoken/ussiZLjofWUhQOWxzcDfPg)\r\n* [Annexes - Projet en entreprise](/rltoken/H8xUts73whBzEJd2zmONHg)\r\n\r\n\u003cbr\u003e\r\n\r\n##### Documents pour RNCP 6\r\n* [REV2 CDA V04 - RNCP 6 - PDF](/rltoken/45mAo4yIajTv2YTMypRI3A)\r\n* [REAC CDA V04 - RNCP 6 - PDF](/rltoken/C1qhVh_bBaUJBbQvvzXmoA)\r\n* [Cahiers des charges - projet en entreprise - RNCP 6](/rltoken/pGBXRSemxPBo7CAq9BmofQ)\r\n* [Cahiers des charges - projet en formation - RNCP 6](/rltoken/deh-JJmZ9LjIhSukwXTneg)\r\n\r\n\u003cbr\u003e\r"</script><div class="project-description-content" data-markdown-converted="true"><h1 id="rncpmthodologiedelardactionduprojet">RNCP - Méthodologie de la rédaction du projet</h1>
<p><br></p>
<h4 id="clarification">Clarification</h4>
<ul>
<li>Ce projet constitue le deuxième point de préparation non-technique pour le RNCP 5 ou le RNCP 6.</li>
<li><strong>IMPORTANT</strong><ul>
<li><strong>Pour le dossier (le rapport) de titre RNCP 5 le nombre de pages hors page de garde, sommaire et annexes doit être entre 30 et 50 pages.</strong></li>
<li><strong>Pour le dossier (le rapport) de titre RNCP 6 le nombre de pages hors page de garde, sommaire et annexes doit être entre 40 et 60 pages.</strong></li></ul></li>
</ul>
<p><br></p>
<h4 id="termessavoir">Termes à savoir</h4>
<ul>
<li><strong>DWWM</strong> : Développeur Web et Web Mobile (RNCP 5)</li>
<li><strong>CDA</strong> : Concepteur Développeur d'Application (RNCP 6)</li>
<li><strong>REAC</strong> : Référenciel Emploi Activités Compétences</li>
<li><strong>REV</strong> : Référenciel D'EValuation</li>
</ul>
<p><br></p>
<h4 id="ressources">Ressources</h4>
<p><br></p>
<h5 id="documentsrncp5et6">Documents RNCP 5 et 6</h5>
<ul>
<li><a href="/rltoken/dDma3Va_cG9KdhJC6Lsxuw" target="_blank" rel="noopener noreferrer">Vidéo - RNCP - Méthodologie de la rédaction</a></li>
<li>Cette vidéo est méthodologique, elle explique comment réaliser, méthodologiquement, un dossier de projet. Ces points sont semblables entre le RNCP 5 et le RNCP 6, le plan à utiliser est indiqué dans chacun des référentiels d'évaluation des titres.</li>
<li><a href="/rltoken/bZ6MYNRsOpPYIvGduocH5Q" target="_blank" rel="noopener noreferrer">Présentation - RNCP - Méthodologie de la rédaction</a></li>
<li><a href="/rltoken/1JgKh1WzgmQL51dB2cmPCQ" target="_blank" rel="noopener noreferrer">Présentation Jury RNCP</a></li>
</ul>
<p><br></p>
<h5 id="documentspourrncp5">Documents pour RNCP 5</h5>
<ul>
<li><a href="/rltoken/rWNmGwbC-Sw9yqpm45gNig" target="_blank" rel="noopener noreferrer">REV2 DWWM V04 - RNCP 5 - PDF</a></li>
<li><a href="/rltoken/rNNA7GZOlPRyWzCeutSYzA" target="_blank" rel="noopener noreferrer">REAC DWWM V04 - RNCP 5 - PDF</a></li>
<li><a href="/rltoken/XLy08i_q6Wr02BS3j3xFwg" target="_blank" rel="noopener noreferrer">Cahier des charges - projet en formation</a></li>
<li><a href="/rltoken/ussiZLjofWUhQOWxzcDfPg" target="_blank" rel="noopener noreferrer">Cahier des charges - projet en entreprise</a></li>
<li><a href="/rltoken/H8xUts73whBzEJd2zmONHg" target="_blank" rel="noopener noreferrer">Annexes - Projet en entreprise</a></li>
</ul>
<p><br></p>
<h5 id="documentspourrncp6">Documents pour RNCP 6</h5>
<ul>
<li><a href="/rltoken/45mAo4yIajTv2YTMypRI3A" target="_blank" rel="noopener noreferrer">REV2 CDA V04 - RNCP 6 - PDF</a></li>
<li><a href="/rltoken/C1qhVh_bBaUJBbQvvzXmoA" target="_blank" rel="noopener noreferrer">REAC CDA V04 - RNCP 6 - PDF</a></li>
<li><a href="/rltoken/pGBXRSemxPBo7CAq9BmofQ" target="_blank" rel="noopener noreferrer">Cahiers des charges - projet en entreprise - RNCP 6</a></li>
<li><a href="/rltoken/deh-JJmZ9LjIhSukwXTneg" target="_blank" rel="noopener noreferrer">Cahiers des charges - projet en formation - RNCP 6</a></li>
</ul>
<p><br></p></div></div>
  </div>
</div>
        </div>
          <div role="tabpanel" class="tab-pane " id="quiz">
              <div class="panel panel-default" id="project-quiz-questions-title">
    <div class="panel-body">

        <div class="alert alert-info">
          <strong>Great!</strong>
          You've completed the quiz successfully! Keep going!
          <span id="quiz_questions_collapse_toggle">(Hide quiz)</span>
        </div>

      <section class="quiz_questions_show_container">
          <div class="quiz_question_item_container" data-role="quiz_question9679" data-position="1">
            <div class=" clearfix" id="quiz_question-9679">

    <h4 class="quiz_question">
        
        Question #0
    </h4>

    <!-- Quiz question Body -->
    <p><strong>Quelles sont les étapes d’organisation pour la rédaction d’un projet ?</strong></p>


    <!-- Quiz question Answers -->
        <ul class="quiz_question_answers" data-question-id="9679">
                <li class="">

  <input type="radio" name="9679" id="9679-1732206823337" value="1732206823337" data-quiz-answer-id="1732206823337" data-quiz-question-id="9679" disabled="disabled">
  <label for="9679-1732206823337"><ul>
<li>1. Choisir son outil</li>
<li>2. choisir son plan</li>
<li>3. réfléchir au contenu du plan</li>
<li>4. construire un plan détaillé</li>
<li>5. rédiger l’introduction</li>
<li>6. rédiger la conclusion</li>
<li>7. rédiger le contenu du plan</li>
<li>8. mettre en page.</li>
</ul>
</label>
</li>

                <li class="">

  <input type="radio" name="9679" id="9679-1732206826256" value="1732206826256" data-quiz-answer-id="1732206826256" data-quiz-question-id="9679" disabled="disabled" checked="checked">
  <label for="9679-1732206826256"><ul>
<li>1. Choisir son outil</li>
<li>2. choisir son plan</li>
<li>3. réfléchir au contenu du plan</li>
<li>4. construire un plan détaillé</li>
<li>5. rédiger l’introduction</li>
<li>6. rédiger la conclusion</li>
<li>7. rédiger le contenu du plan</li>
<li>8. mettre en page</li>
<li>9. faire relire.</li>
</ul>
</label>
</li>

                <li class="">

  <input type="radio" name="9679" id="9679-1732206835144" value="1732206835144" data-quiz-answer-id="1732206835144" data-quiz-question-id="9679" disabled="disabled">
  <label for="9679-1732206835144"><ul>
<li>1. rédiger l’introduction</li>
<li>2. Rédiger le contenu</li>
<li>3. rédiger la conclusion</li>
<li>4. mettre en page</li>
<li>5. faire relire</li>
</ul>
</label>
</li>

        </ul>

    <!-- Quiz question Tips -->

</div>

          </div>
          <div class="quiz_question_item_container" data-role="quiz_question9680" data-position="2">
            <div class=" clearfix" id="quiz_question-9680">

    <h4 class="quiz_question">
        
        Question #1
    </h4>

    <!-- Quiz question Body -->
    <p><strong>Suis-je libre de choisir mon plan ?</strong></p>


    <!-- Quiz question Answers -->
        <ul class="quiz_question_answers" data-question-id="9680">
                <li class="">

  <input type="radio" name="9680" id="9680-1732206872712" value="1732206872712" data-quiz-answer-id="1732206872712" data-quiz-question-id="9680" disabled="disabled">
  <label for="9680-1732206872712"><p>Oui, le plan est libre</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9680" id="9680-1732206879636" value="1732206879636" data-quiz-answer-id="1732206879636" data-quiz-question-id="9680" disabled="disabled" checked="checked">
  <label for="9680-1732206879636"><p>Non, le plan est fourni par le référentiel (Rev2)</p>
</label>
</li>

        </ul>

    <!-- Quiz question Tips -->

</div>

          </div>
          <div class="quiz_question_item_container" data-role="quiz_question9681" data-position="3">
            <div class=" clearfix" id="quiz_question-9681">

    <h4 class="quiz_question">
        
        Question #2
    </h4>

    <!-- Quiz question Body -->
    <p><strong>Pourquoi simplement écrire mes idées dans les parties du plan, sans les rédiger ?</strong></p>


    <!-- Quiz question Answers -->
        <ul class="quiz_question_answers" data-question-id="9681">
                <li class="">

  <input type="radio" name="9681" id="9681-1732207037472" value="1732207037472" data-quiz-answer-id="1732207037472" data-quiz-question-id="9681" disabled="disabled" checked="checked">
  <label for="9681-1732207037472"><p>Pour que je puisse les organiser plus facilement</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9681" id="9681-1732207043873" value="1732207043873" data-quiz-answer-id="1732207043873" data-quiz-question-id="9681" disabled="disabled">
  <label for="9681-1732207043873"><p>Pour ne pas perdre de temps à tout écrire tout de suite</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9681" id="9681-1732207053305" value="1732207053305" data-quiz-answer-id="1732207053305" data-quiz-question-id="9681" disabled="disabled">
  <label for="9681-1732207053305"><p>Car c’est accepté par le référentiel</p>
</label>
</li>

        </ul>

    <!-- Quiz question Tips -->

</div>

          </div>
          <div class="quiz_question_item_container" data-role="quiz_question9682" data-position="4">
            <div class=" clearfix" id="quiz_question-9682">

    <h4 class="quiz_question">
        
        Question #3
    </h4>

    <!-- Quiz question Body -->
    <p><strong>À quoi sert l’introduction ?</strong></p>


    <!-- Quiz question Answers -->
        <ul class="quiz_question_answers" data-question-id="9682">
                <li class="">

  <input type="radio" name="9682" id="9682-1732207093921" value="1732207093921" data-quiz-answer-id="1732207093921" data-quiz-question-id="9682" disabled="disabled">
  <label for="9682-1732207093921"><p>Pour ne pas rentrer tout de suite dans le sujet</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9682" id="9682-1732207101168" value="1732207101168" data-quiz-answer-id="1732207101168" data-quiz-question-id="9682" disabled="disabled" checked="checked">
  <label for="9682-1732207101168"><p>À donner le contexte de mon projet</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9682" id="9682-1732207108394" value="1732207108394" data-quiz-answer-id="1732207108394" data-quiz-question-id="9682" disabled="disabled">
  <label for="9682-1732207108394"><p>À rajouter du contenu à mon dossier</p>
</label>
</li>

        </ul>

    <!-- Quiz question Tips -->

</div>

          </div>
          <div class="quiz_question_item_container" data-role="quiz_question9683" data-position="5">
            <div class=" clearfix" id="quiz_question-9683">

    <h4 class="quiz_question">
        
        Question #4
    </h4>

    <!-- Quiz question Body -->
    <p><strong>Que peut-on trouver dans la conclusion ?</strong></p>


    <!-- Quiz question Answers -->
        <ul class="quiz_question_answers" data-question-id="9683">
                <li class="">

  <input type="checkbox" name="9683" id="9683-1732207198169" value="1732207198169" data-quiz-answer-id="1732207198169" data-quiz-question-id="9683" disabled="disabled" checked="checked">
  <label for="9683-1732207198169"><p>L’apport professionnel du projet</p>
</label>
</li>

                <li class="">

  <input type="checkbox" name="9683" id="9683-1732207201561" value="1732207201561" data-quiz-answer-id="1732207201561" data-quiz-question-id="9683" disabled="disabled" checked="checked">
  <label for="9683-1732207201561"><p>L’apport personnel du projet</p>
</label>
</li>

                <li class="">

  <input type="checkbox" name="9683" id="9683-1732207207457" value="1732207207457" data-quiz-answer-id="1732207207457" data-quiz-question-id="9683" disabled="disabled" checked="checked">
  <label for="9683-1732207207457"><p>Une ouverture</p>
</label>
</li>

                <li class="">

  <input type="checkbox" name="9683" id="9683-1732207216064" value="1732207216064" data-quiz-answer-id="1732207216064" data-quiz-question-id="9683" disabled="disabled" checked="checked">
  <label for="9683-1732207216064"><p>Des remerciements</p>
</label>
</li>

        </ul>

    <!-- Quiz question Tips -->

</div>

          </div>
          <div class="quiz_question_item_container" data-role="quiz_question9684" data-position="6">
            <div class=" clearfix" id="quiz_question-9684">

    <h4 class="quiz_question">
        
        Question #5
    </h4>

    <!-- Quiz question Body -->
    <p><strong>La mise en page de mon dossier doit contenir :</strong></p>


    <!-- Quiz question Answers -->
        <ul class="quiz_question_answers" data-question-id="9684">
                <li class="">

  <input type="checkbox" name="9684" id="9684-1732207233155" value="1732207233155" data-quiz-answer-id="1732207233155" data-quiz-question-id="9684" disabled="disabled" checked="checked">
  <label for="9684-1732207233155"><p>Une page de garde</p>
</label>
</li>

                <li class="">

  <input type="checkbox" name="9684" id="9684-1732207240128" value="1732207240128" data-quiz-answer-id="1732207240128" data-quiz-question-id="9684" disabled="disabled" checked="checked">
  <label for="9684-1732207240128"><p>Un sommaire</p>
</label>
</li>

                <li class="">

  <input type="checkbox" name="9684" id="9684-1732207249032" value="1732207249032" data-quiz-answer-id="1732207249032" data-quiz-question-id="9684" disabled="disabled" checked="checked">
  <label for="9684-1732207249032"><p>Un en-tête</p>
</label>
</li>

                <li class="">

  <input type="checkbox" name="9684" id="9684-1732207255713" value="1732207255713" data-quiz-answer-id="1732207255713" data-quiz-question-id="9684" disabled="disabled" checked="checked">
  <label for="9684-1732207255713"><p>Un pied de page</p>
</label>
</li>

                <li class="">

  <input type="checkbox" name="9684" id="9684-1732207265240" value="1732207265240" data-quiz-answer-id="1732207265240" data-quiz-question-id="9684" disabled="disabled">
  <label for="9684-1732207265240"><p>Des reliures</p>
</label>
</li>

        </ul>

    <!-- Quiz question Tips -->

</div>

          </div>
          <div class="quiz_question_item_container" data-role="quiz_question9685" data-position="7">
            <div class=" clearfix" id="quiz_question-9685">

    <h4 class="quiz_question">
        
        Question #6
    </h4>

    <!-- Quiz question Body -->
    <p><strong>A quelle deadline dois-je rendre mon dossier de projet pour la manual review ?</strong></p>


    <!-- Quiz question Answers -->
        <ul class="quiz_question_answers" data-question-id="9685">
                <li class="">

  <input type="radio" name="9685" id="9685-1732207292969" value="1732207292969" data-quiz-answer-id="1732207292969" data-quiz-question-id="9685" disabled="disabled">
  <label for="9685-1732207292969"><p>M - 1</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9685" id="9685-1732207300760" value="1732207300760" data-quiz-answer-id="1732207300760" data-quiz-question-id="9685" disabled="disabled" checked="checked">
  <label for="9685-1732207300760"><p>S - 3</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9685" id="9685-1732207306400" value="1732207306400" data-quiz-answer-id="1732207306400" data-quiz-question-id="9685" disabled="disabled">
  <label for="9685-1732207306400"><p>S - 2</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9685" id="9685-1732207312120" value="1732207312120" data-quiz-answer-id="1732207312120" data-quiz-question-id="9685" disabled="disabled">
  <label for="9685-1732207312120"><p>S - 1</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9685" id="9685-1732207320153" value="1732207320153" data-quiz-answer-id="1732207320153" data-quiz-question-id="9685" disabled="disabled">
  <label for="9685-1732207320153"><p>J - J</p>
</label>
</li>

        </ul>

    <!-- Quiz question Tips -->

</div>

          </div>
          <div class="quiz_question_item_container" data-role="quiz_question9686" data-position="8">
            <div class=" clearfix" id="quiz_question-9686">

    <h4 class="quiz_question">
        
        Question #7
    </h4>

    <!-- Quiz question Body -->
    <p><strong>A quelle deadline dois-je rendre mon dossier de projet à mon équipe campus pour l’envoi aux jurés ?</strong></p>


    <!-- Quiz question Answers -->
        <ul class="quiz_question_answers" data-question-id="9686">
                <li class="">

  <input type="radio" name="9686" id="9686-1732207343616" value="1732207343616" data-quiz-answer-id="1732207343616" data-quiz-question-id="9686" disabled="disabled">
  <label for="9686-1732207343616"><p>M - 1</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9686" id="9686-1732207348864" value="1732207348864" data-quiz-answer-id="1732207348864" data-quiz-question-id="9686" disabled="disabled">
  <label for="9686-1732207348864"><p>S - 3</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9686" id="9686-1732207354149" value="1732207354149" data-quiz-answer-id="1732207354149" data-quiz-question-id="9686" disabled="disabled">
  <label for="9686-1732207354149"><p>S - 2</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9686" id="9686-1732207357515" value="1732207357515" data-quiz-answer-id="1732207357515" data-quiz-question-id="9686" disabled="disabled" checked="checked">
  <label for="9686-1732207357515"><p>S - 1</p>
</label>
</li>

                <li class="">

  <input type="radio" name="9686" id="9686-1732207361622" value="1732207361622" data-quiz-answer-id="1732207361622" data-quiz-question-id="9686" disabled="disabled">
  <label for="9686-1732207361622"><p>J - J</p>
</label>
</li>

        </ul>

    <!-- Quiz question Tips -->

</div>

          </div>

      </section>
    </div>
  </div>

          </div>
      </div>
    </div>

          
  <div class="d-flex justify-content-between align-items-center gap flex-wrap" id="task-heading-row" style="margin-bottom: 1rem;">
    <h2 id="task-container" class="mt-0 mb-0">Tasks</h2>
        <div class="report-issue-tasks-heading" style="flex-shrink: 0; margin-left: auto;">
      <button type="button" class="btn btn-default btn-sm" data-toggle="modal" data-target="#report-issue-modal">
        <i class="glyphicon glyphicon-send" aria-hidden="true"></i>
        Report an issue
      </button>
    </div>

  <div class="modal fade" id="report-issue-modal" tabindex="-1" role="dialog" aria-labelledby="report-issue-title">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <form action="/projects/3384/issue_reports" accept-charset="UTF-8" method="post"><input type="hidden" name="authenticity_token" value="n3TSY6AC0YTK8U0hg4LjFbZX5uo3oQ6sO5FJFiQMR0mU85dttkvj8aRh_v1wHMhnfNTocFJuFA4XWa7ULpJwcw" autocomplete="off">
          <div class="modal-header">
            <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
            <h4 class="modal-title" id="report-issue-title">Report an issue</h4>
          </div>
          <div class="modal-body">
            <p class="text-muted">Your message is sent to the academic team. Please be specific so we can fix it quickly.</p>
            <div class="form-group">
              <label for="issue_task_id">Related task (optional)</label>
              <input type="hidden" name="task_index" id="issue_task_index" value="" autocomplete="off">
              <select name="task_id" id="issue_task_id" class="form-control">
                <option value="">Not specific to one task</option>
                  <option value="33267" data-task-index="0">Manuel Review du dossier de projet (le rapport) - RNCP 5</option>
                  <option value="33311" data-task-index="1">Manuel Review du dossier de projet (le rapport) - RNCP 6</option>
              </select>
              <script>
                (function () {
                  var sel = document.getElementById('issue_task_id');
                  var hid = document.getElementById('issue_task_index');
                  if (!sel || !hid) return;
                  function sync() {
                    var opt = sel.options[sel.selectedIndex];
                    hid.value = opt && opt.getAttribute('data-task-index') != null ? opt.getAttribute('data-task-index') : '';
                  }
                  sel.addEventListener('change', sync);
                  sync();
                })();
              </script>
            </div>
            <div class="form-group">
              <label for="issue_category">What kind of problem is it?</label>
              <select name="category" id="issue_category" class="form-control" required="">
                <option value="">Choose a category…</option>
                  <option value="resources">Problem with resources / links</option>
                  <option value="content">Problem with content / instructions</option>
                  <option value="checker">Problem with the checker</option>
                  <option value="other">Other</option>
              </select>
            </div>
            <div class="form-group">
              <label for="issue_message">Describe the issue</label>
              <textarea name="message" id="issue_message" class="form-control" rows="5" required="" maxlength="10000" placeholder="What went wrong? Which task, link, or checker output (if applicable)?"></textarea>
            </div>
          </div>
          <div class="modal-footer">
            <button type="button" class="btn btn-default" data-dismiss="modal">Cancel</button>
            <button type="submit" class="btn btn-primary">Send report</button>
          </div>
</form>      </div>
    </div>
  </div>

  </div>

  <div class="col-sm-12 col-md-12 col-lg-8 xol-xl-9" data-current-task-index="0" data-total-tasks="2">
    <!-- All Tasks Display (initially hidden, shown one at a time via JS) -->
      <div class="task-container" data-role="task33267" data-position="1" id="task-num-0" style="display: block;">
        <div class="panel panel-default task-card " id="task-33267">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>0. Manuel Review du dossier de projet (le rapport) - RNCP 5</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33267" data-batch-id="1470" data-toggle="modal" data-target="#task-33267-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"* Cette tâche contient une check list qui permet de vérifier le dossier de projet RNCP 5.\r\n* Si vous voulez voir sur quoi vous serez évalué dans cette tâche, vous devez consulter [ce fichier PDF](/rltoken/pE-iybTSsZuKuJd0Y3iS2w).\r\n* Si vous passez le RNCP 6, vous n'êtes pas obligé de faire cette tâche."</script><div class="task-description-content" data-markdown-converted="true"><ul>
<li>Cette tâche contient une check list qui permet de vérifier le dossier de projet RNCP 5.</li>
<li>Si vous voulez voir sur quoi vous serez évalué dans cette tâche, vous devez consulter <a href="/rltoken/pE-iybTSsZuKuJd0Y3iS2w" target="_blank" rel="noopener noreferrer">ce fichier PDF</a>.</li>
<li>Si vous passez le RNCP 6, vous n'êtes pas obligé de faire cette tâche.</li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->
    
    <div class="task-score-block">
      <h4 class="task-section-heading">Score of the task</h4>
      <div id="task-33267-score-info-container" class="task-result-toggle task-score-in-description" data-task-id="33267" style="background: linear-gradient(135deg, #f8d7da 0%, #f5c6cb 100%); border-radius: 8px; padding: 12px 16px; border: 2px solid #dc3545; box-shadow: 0 2px 4px rgba(0,0,0,0.1); cursor: pointer;">
        <div class="text-center">
          <div style="font-size: 32px; font-weight: 900; line-height: 1; margin-bottom: 4px;" class="text-danger">
            <span class="text-danger" id="task-33267-score-info-score" style="text-shadow: 0 1px 2px rgba(0,0,0,0.1);">0</span>
            <span class="text-muted" id="task-33267-score-info-points" style="font-size: 20px; font-weight: 600;">/42</span>
            <span class="text-muted" style="font-size: 14px; font-weight: 500; margin-left: 4px;">
              pts
            </span>
          </div>
          <div style="margin-top: 6px;">
            <span class="label label-danger" id="task-33267-score-info-percentage" style="font-size: 13px; padding: 4px 10px; font-weight: bold; border-radius: 12px;">0.0%</span>
          </div>
          <div id="task-33267-correction-requests-container" style="margin-top: 8px; display: none;">
            <span class="label label-success task-result-toggle" id="task-33267-correction-requests-label" data-task-id="33267" style="font-size: 11px; padding: 4px 8px; cursor: pointer; display: inline-block;">
              <span class="glyphicon glyphicon-exclamation-sign"></span> <span id="task-33267-correction-requests-count">0</span> correction requests
            </span>
          </div>
        </div>
      </div>
    </div>

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        




<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">

</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33267-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33267-users-done-modal" data-task-id="33267" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "0. Manuel Review du dossier de projet (le rapport) - RNCP 5"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>
      <div class="task-container" data-role="task33311" data-position="2" id="task-num-1" style="display: none;">
        <div class="panel panel-default task-card " id="task-33311">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>1. Manuel Review du dossier de projet (le rapport) - RNCP 6</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33311" data-batch-id="1470" data-toggle="modal" data-target="#task-33311-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"* Cette tâche contient une check liste qui permet de vérifier le dossier de projet pour le titre RNCP 6.\r\n* Si vous voulez voir sur quoi vous serez évalué dans cette tâche, vous devez consulter [ce fichier PDF](/rltoken/W_c_YyF99M4R-9XOhLs1jw).\r\n* Si vous passez le RNCP 5, vous n'êtes pas obligé de faire cette tâche."</script><div class="task-description-content" data-markdown-converted="true"><ul>
<li>Cette tâche contient une check liste qui permet de vérifier le dossier de projet pour le titre RNCP 6.</li>
<li>Si vous voulez voir sur quoi vous serez évalué dans cette tâche, vous devez consulter <a href="/rltoken/W_c_YyF99M4R-9XOhLs1jw" target="_blank" rel="noopener noreferrer">ce fichier PDF</a>.</li>
<li>Si vous passez le RNCP 5, vous n'êtes pas obligé de faire cette tâche.</li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->
    
    <div class="task-score-block">
      <h4 class="task-section-heading">Score of the task</h4>
      <div id="task-33311-score-info-container" class="task-result-toggle task-score-in-description" data-task-id="33311" style="background: linear-gradient(135deg, #f8d7da 0%, #f5c6cb 100%); border-radius: 8px; padding: 12px 16px; border: 2px solid #dc3545; box-shadow: 0 2px 4px rgba(0,0,0,0.1); cursor: pointer;">
        <div class="text-center">
          <div style="font-size: 32px; font-weight: 900; line-height: 1; margin-bottom: 4px;" class="text-danger">
            <span class="text-danger" id="task-33311-score-info-score" style="text-shadow: 0 1px 2px rgba(0,0,0,0.1);">0</span>
            <span class="text-muted" id="task-33311-score-info-points" style="font-size: 20px; font-weight: 600;">/25</span>
            <span class="text-muted" style="font-size: 14px; font-weight: 500; margin-left: 4px;">
              pts
            </span>
          </div>
          <div style="margin-top: 6px;">
            <span class="label label-danger" id="task-33311-score-info-percentage" style="font-size: 13px; padding: 4px 10px; font-weight: bold; border-radius: 12px;">0.0%</span>
          </div>
          <div id="task-33311-correction-requests-container" style="margin-top: 8px; display: none;">
            <span class="label label-success task-result-toggle" id="task-33311-correction-requests-label" data-task-id="33311" style="font-size: 11px; padding: 4px 8px; cursor: pointer; display: inline-block;">
              <span class="glyphicon glyphicon-exclamation-sign"></span> <span id="task-33311-correction-requests-count">0</span> correction requests
            </span>
          </div>
        </div>
      </div>
    </div>

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        




<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">

</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33311-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33311-users-done-modal" data-task-id="33311" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "1. Manuel Review du dossier de projet (le rapport) - RNCP 6"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>

    <!-- Task List Header with Progress Indicator -->
    <div class="panel panel-default" style="margin-top: 20px; margin-bottom: 20px; background-color: #f5f5f5; border-radius: 8px;">
      <div class="panel-body" style="padding: 20px;">
        <div class="d-flex align-items-center justify-content-center mb-3">
          <div style="margin-right: 10px;">
            <svg class="tasks-list-header-svg" width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <!-- Hamburger menu lines -->
              <path d="M3 6h18M3 12h18M3 18h18" stroke="#dc3545" stroke-width="2" stroke-linecap="round"></path>
              <!-- Checkmarks on top two lines -->
              <path d="M6 6L8 8L10 6" stroke="#dc3545" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" fill="none"></path>
              <path d="M6 12L8 14L10 12" stroke="#dc3545" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" fill="none"></path>
              <!-- Dot on bottom line -->
              <circle cx="8" cy="18" r="2" fill="#dc3545"></circle>
            </svg>
          </div>
          <h3 class="panel-title" style="margin: 0; font-weight: bold; color: #333;">
            Tasks list
          </h3>
        </div>
        
        <!-- Progress Indicator -->
        <div id="task-progress-indicator-wrapper" style="margin: 20px 0; overflow-x: auto; overflow-y: hidden; -webkit-overflow-scrolling: touch; scrollbar-width: none; -ms-overflow-style: none; width: 100%;">
          <style>
            #task-progress-indicator-wrapper::-webkit-scrollbar {
              display: none;
            }
            #task-progress-indicator {
              width: 100%;
            }
          </style>
          <div id="task-progress-indicator" class="d-flex align-items-center justify-content-center" style="min-width: max-content; padding: 10px 0; width: 100%;">
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="0">
                <div class="task-progress-circle task-progress-circle--current" data-task-index="0" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #dc3545;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #dc3545;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  0
                </div>
                
                <!-- Connector Line -->
                  <div class="task-connector-line" style="
                         width: 40px;
                         height: 2px;
                         background-color: #d3d3d3;
                         margin: 0 5px;
                         flex-shrink: 0;
                       "></div>
              </div>
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="1">
                <div class="task-progress-circle" data-task-index="1" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #d3d3d3;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #666;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  1
                </div>
                
                <!-- Connector Line -->
              </div>
          </div>
        </div>
        
        <!-- Navigation Buttons -->
        <div id="task-list-nav-buttons" class="d-flex justify-content-between align-items-center" style="margin-top: 20px;">
            <div></div>
          
          <span id="task-counter" style="color: #666; font-weight: bold;" data-translation-template="Task %{current} of %{total}">Task 0 of 1</span>
          
            <button id="task-nav-next" class="btn btn-primary" data-task-index="1">
              <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
            </button>
        </div>
      </div>
    </div>

  </div>
  
    <div class="col-sm-12 col-md-12 hidden-lg">
        <div data-react-class="projects/ProjectReview" data-react-props="{&quot;style&quot;:&quot;line&quot;,&quot;correction&quot;:{&quot;statusURI&quot;:&quot;/corrections/1963644/status_self_paced.json&quot;,&quot;startReviewURI&quot;:&quot;/corrections/1963644/start_auto_review_self_paced.json&quot;},&quot;csrfToken&quot;:&quot;V9d-AN7AEo0xpikaSt71AI62lsLyL1B0sb4BjkE0eGdcUDsOyIkg-F82msa5QN5yRDWYWJfgStadduZMS6pPXQ&quot;,&quot;nextProject&quot;:{&quot;details&quot;:{&quot;curriculum_completed&quot;:false,&quot;message&quot;:&quot;Next project: RNCP - Préparation non-technique - Dossier Professionnel&quot;,&quot;uri&quot;:&quot;/projects/3385&quot;},&quot;fetchURI&quot;:&quot;/projects/3384/next&quot;},&quot;pollingInterval&quot;:10000,&quot;progress&quot;:{&quot;auto_review&quot;:{&quot;can_execute&quot;:true,&quot;completion&quot;:null,&quot;inability_to_execute_reason&quot;:null},&quot;tasks&quot;:[{&quot;id&quot;:33267,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:42,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33311,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:25,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0}],&quot;summary&quot;:{&quot;completion&quot;:0.0,&quot;score&quot;:{&quot;mandatory&quot;:null,&quot;optional&quot;:null}},&quot;can_skip&quot;:true,&quot;can_start_peer_review&quot;:false},&quot;peerReview&quot;:{&quot;availableReviewersURI&quot;:&quot;/corrections/1963644/available_reviewers.json&quot;,&quot;canReviewPeerDirectly&quot;:true,&quot;correctCorrectionURI&quot;:&quot;https://intranet.hbtn.io/corrections/1963644/correct&quot;,&quot;qaReviewsURI&quot;:&quot;/corrections/to_review&quot;,&quot;readyForReviewURI&quot;:&quot;/corrections/1963644/toggle_ready_for_review.json&quot;,&quot;reviewDeadline&quot;:null,&quot;synchronousManualReview&quot;:false},&quot;project&quot;:{&quot;completion&quot;:0.0,&quot;id&quot;:3384,&quot;index&quot;:0,&quot;isAccessible&quot;:true,&quot;isOptional&quot;:false,&quot;imagePath&quot;:&quot;/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png&quot;,&quot;name&quot;:&quot;RNCP - Préparation non-technique - Méthodologie de la rédaction du projet&quot;,&quot;score&quot;:{&quot;mandatory&quot;:0.0,&quot;optional&quot;:0.0},&quot;tasksCount&quot;:0,&quot;correctionType&quot;:&quot;only_manual&quot;},&quot;skipURI&quot;:&quot;/corrections/1963644/skip&quot;,&quot;taskLevelReviewTypeHumanized&quot;:null,&quot;hasManualChecks&quot;:true}" data-react-cache-id="projects/ProjectReview-0"><div class="panel panel-default"><div class="panel-heading"><h3 class="panel-title">Score</h3></div><div class="panel-body"><div class="align-items-center gap-5 d-flex"><div class="pathway" style="padding: 10px 30px 40px;"><div class="project-circle project-circle-on-tile" style="border-radius: 100%; box-shadow: rgb(229, 230, 230) 10px 20px 10px; height: 125px; margin: auto; padding: 5px; width: 125px;"><div data-test-id="CircularProgressbarWithChildren"><div style="position: relative; width: 100%; height: 100%;"><svg class="CircularProgressbar " viewBox="0 0 100 100" data-test-id="CircularProgressbar" style="height: 115px; vertical-align: middle; width: 115px;"><path class="CircularProgressbar-trail" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 0px;"></path><path class="CircularProgressbar-path" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 304.734px;"></path></svg><div data-test-id="CircularProgressbarWithChildren__children" style="position: absolute; width: 100%; height: 100%; margin-top: -100%; display: flex; flex-direction: column; justify-content: center; align-items: center;"><div class="position-relative"><div class="align-items-center d-flex justify-content-center project-circle-body active" style="border-radius: 100%; height: 100px; width: 100px;"><img alt="Project badge" src="/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png" width="60%"></div><div class="p-1 position-absolute project-circle-score text-center" style="border-radius: 10px; width: auto; max-width: 100%; min-width: 120px; left: 50%; transform: translateX(-50%);"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Score Mandatory Tasks"><span class="d-block">0%</span></span></div></div></div></div></div></div></div><div style="display: flex; flex-direction: column; justify-content: center; align-items: center;"><p class="mb-2 text-primary"></p><p>When you are ready to be reviewed, share your link to your peers.</p><div class="modal fade" id="available-reviewers-modal"><div class="modal-dialog"><div class="modal-content"><div class="modal-header"><button aria-label="Close" class="close" data-dismiss="modal" type="button"><span aria-hidden="true">×</span></button><h4 class="modal-title">Contact one of your peers</h4></div><div class="modal-body"><div class="block-spinner" style="text-align: center;"><div style="animation: 1.4s ease-in-out -0.32s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div><div style="animation: 1.4s ease-in-out -0.16s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div><div style="animation: 1.4s ease-in-out 0s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div></div></div></div></div></div><div class="input-group d-block my-2"><span class="form-control user-select-all max-width-250-ellipsis">https://intranet.hbtn.io/corrections/1963644/correct</span><span class="input-group-btn"><a class="btn btn-default"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Click to copy"><span role="button"><i aria-hidden="true" class="fa fa-clipboard fa-fw"></i></span></span></a></span></div></div></div></div></div></div>

      
          <div class="panel panel-default project-navigation-buttons" style="margin-bottom: 20px; margin-top: 20px; clear: both;">
            <div class="panel-body">
              <div class="d-flex justify-content-around flex-wrap" style="gap: 10px;">
                  <div>
                    <a data-toggle="tooltip" title="" class="btn btn-primary" role="button" href="/projects/3383" data-original-title="RNCP - Préparation non-technique - Présentation des attendus">
                      <span class="glyphicon glyphicon-arrow-left" aria-hidden="true"></span> Previous project
</a>                  </div>
                  <div>
                      <form action="/corrections/1963644/skip" method="post" style="display: inline;">
                        <input name="authenticity_token" type="hidden" value="n3TSY6AC0YTK8U0hg4LjFbZX5uo3oQ6sO5FJFiQMR0mU85dttkvj8aRh_v1wHMhnfNTocFJuFA4XWa7ULpJwcw">
                        <button class="btn btn-primary" type="submit">
                          Next project <span class="glyphicon glyphicon-arrow-right" aria-hidden="true"></span>
                        </button>
                      </form>
                  </div>
              </div>
            </div>
          </div>
    </div>

  <div class="col-xl-3 col-lg-4 hidden-xs hidden-sm hidden-md sticky-nav">
          <div data-react-class="projects/ProjectReview" data-react-props="{&quot;style&quot;:&quot;column&quot;,&quot;correction&quot;:{&quot;statusURI&quot;:&quot;/corrections/1963644/status_self_paced.json&quot;,&quot;startReviewURI&quot;:&quot;/corrections/1963644/start_auto_review_self_paced.json&quot;},&quot;csrfToken&quot;:&quot;lYPsfcysm-qiblmocxi45Kal2apFQEJSMeouR141oIeeBKlz2uWpn8z-6nSAhpOWbCbXMCCPWPAdIsmFVKuXvQ&quot;,&quot;nextProject&quot;:{&quot;details&quot;:{&quot;curriculum_completed&quot;:false,&quot;message&quot;:&quot;Next project: RNCP - Préparation non-technique - Dossier Professionnel&quot;,&quot;uri&quot;:&quot;/projects/3385&quot;},&quot;fetchURI&quot;:&quot;/projects/3384/next&quot;},&quot;pollingInterval&quot;:10000,&quot;progress&quot;:{&quot;auto_review&quot;:{&quot;can_execute&quot;:true,&quot;completion&quot;:null,&quot;inability_to_execute_reason&quot;:null},&quot;tasks&quot;:[{&quot;id&quot;:33267,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:42,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33311,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:25,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0}],&quot;summary&quot;:{&quot;completion&quot;:0.0,&quot;score&quot;:{&quot;mandatory&quot;:null,&quot;optional&quot;:null}},&quot;can_skip&quot;:true,&quot;can_start_peer_review&quot;:false},&quot;peerReview&quot;:{&quot;availableReviewersURI&quot;:&quot;/corrections/1963644/available_reviewers.json&quot;,&quot;canReviewPeerDirectly&quot;:true,&quot;correctCorrectionURI&quot;:&quot;https://intranet.hbtn.io/corrections/1963644/correct&quot;,&quot;qaReviewsURI&quot;:&quot;/corrections/to_review&quot;,&quot;readyForReviewURI&quot;:&quot;/corrections/1963644/toggle_ready_for_review.json&quot;,&quot;reviewDeadline&quot;:null,&quot;synchronousManualReview&quot;:false},&quot;project&quot;:{&quot;completion&quot;:0.0,&quot;id&quot;:3384,&quot;index&quot;:0,&quot;isAccessible&quot;:true,&quot;isOptional&quot;:false,&quot;imagePath&quot;:&quot;/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png&quot;,&quot;name&quot;:&quot;RNCP - Préparation non-technique - Méthodologie de la rédaction du projet&quot;,&quot;score&quot;:{&quot;mandatory&quot;:0.0,&quot;optional&quot;:0.0},&quot;tasksCount&quot;:0,&quot;correctionType&quot;:&quot;only_manual&quot;},&quot;skipURI&quot;:&quot;/corrections/1963644/skip&quot;,&quot;taskLevelReviewTypeHumanized&quot;:null,&quot;hasManualChecks&quot;:true}" data-react-cache-id="projects/ProjectReview-0"><div class="panel panel-default"><div class="panel-heading"><h3 class="panel-title">Score</h3></div><div class="panel-body"><div class="align-items-center gap-5 "><div class="pathway" style="padding: 10px 30px 40px;"><div class="project-circle project-circle-on-tile" style="border-radius: 100%; box-shadow: rgb(229, 230, 230) 10px 20px 10px; height: 125px; margin: auto; padding: 5px; width: 125px;"><div data-test-id="CircularProgressbarWithChildren"><div style="position: relative; width: 100%; height: 100%;"><svg class="CircularProgressbar " viewBox="0 0 100 100" data-test-id="CircularProgressbar" style="height: 115px; vertical-align: middle; width: 115px;"><path class="CircularProgressbar-trail" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 0px;"></path><path class="CircularProgressbar-path" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 304.734px;"></path></svg><div data-test-id="CircularProgressbarWithChildren__children" style="position: absolute; width: 100%; height: 100%; margin-top: -100%; display: flex; flex-direction: column; justify-content: center; align-items: center;"><div class="position-relative"><div class="align-items-center d-flex justify-content-center project-circle-body active" style="border-radius: 100%; height: 100px; width: 100px;"><img alt="Project badge" src="/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png" width="60%"></div><div class="p-1 position-absolute project-circle-score text-center" style="border-radius: 10px; width: auto; max-width: 100%; min-width: 120px; left: 50%; transform: translateX(-50%);"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Score Mandatory Tasks"><span class="d-block">0%</span></span></div></div></div></div></div></div></div><div style="display: flex; flex-direction: column; justify-content: center; align-items: center;"><p class="mb-2 text-primary"></p><p>When you are ready to be reviewed, share your link to your peers.</p><div class="modal fade" id="available-reviewers-modal"><div class="modal-dialog"><div class="modal-content"><div class="modal-header"><button aria-label="Close" class="close" data-dismiss="modal" type="button"><span aria-hidden="true">×</span></button><h4 class="modal-title">Contact one of your peers</h4></div><div class="modal-body"><div class="block-spinner" style="text-align: center;"><div style="animation: 1.4s ease-in-out -0.32s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div><div style="animation: 1.4s ease-in-out -0.16s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div><div style="animation: 1.4s ease-in-out 0s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div></div></div></div></div></div><div class="input-group d-block my-2"><span class="form-control user-select-all max-width-250-ellipsis">https://intranet.hbtn.io/corrections/1963644/correct</span><span class="input-group-btn"><a class="btn btn-default"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Click to copy"><span role="button"><i aria-hidden="true" class="fa fa-clipboard fa-fw"></i></span></span></a></span></div></div></div></div></div></div>

        
            <div class="panel panel-default project-navigation-buttons" style="margin-bottom: 20px; margin-top: 20px; clear: both;">
              <div class="panel-body">
                <div class="d-flex justify-content-around flex-wrap" style="gap: 10px;">
                    <div>
                      <a data-toggle="tooltip" title="" class="btn btn-primary" role="button" href="/projects/3383" data-original-title="RNCP - Préparation non-technique - Présentation des attendus">
                        <span class="glyphicon glyphicon-arrow-left" aria-hidden="true"></span> Previous project
</a>                    </div>
                    <div>
                        <form action="/corrections/1963644/skip" method="post" style="display: inline;">
                          <input name="authenticity_token" type="hidden" value="n3TSY6AC0YTK8U0hg4LjFbZX5uo3oQ6sO5FJFiQMR0mU85dttkvj8aRh_v1wHMhnfNTocFJuFA4XWa7ULpJwcw">
                          <button class="btn btn-primary" type="submit">
                            Next project <span class="glyphicon glyphicon-arrow-right" aria-hidden="true"></span>
                          </button>
                        </form>
                    </div>
                </div>
              </div>
            </div>

    <div class="panel panel-default task-card">
      <div class="panel-heading panel-heading-actions">
        <h3 class="panel-title">
          Tasks list
        </h3>
      </div>
      <div class="panel-body task-list">
          <div class="task-button d-flex justify-content-between active" data-task-index="0" data-task-id="33267" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; background-color: #f0f0f0; border-left: 3px solid #dc3545;" role="button">
            <div class="task-title-list">
              0. <code>Manuel Review du dossier de projet (le rapport) - RNCP 5</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

                <strong class="ml-2 text-danger" style="font-size: 14px; min-width: 50px; text-align: right;">
                  0/42
                </strong>
            </div>
          </div>
          <div class="task-button d-flex justify-content-between" data-task-index="1" data-task-id="33311" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; " role="button">
            <div class="task-title-list">
              1. <code>Manuel Review du dossier de projet (le rapport) - RNCP 6</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

                <strong class="ml-2 text-danger" style="font-size: 14px; min-width: 50px; text-align: right;">
                  0/25
                </strong>
            </div>
          </div>
      </div>
    </div>
  </div>





</div>



      </article>
    </main>
      <div class="modal fade" id="search-modal" tabindex="-1" role="dialog" aria-labelledby="search-modal-label">
    <div class="modal-dialog modal-md">
        <div class="modal-content">
            <div class="modal-header">
                <div id="search-bar-container">
    <input id="search-bar" type="text" name="hbtn-search-bar" placeholder="✨Start search by typing in this field✨">
</div>

            </div>
            <div class="modal-body">
                <div id="modal-spinner" class="spinner gap">
                    <div class="bounce1"></div>
                    <div class="bounce2"></div>
                    <div class="bounce3"></div>
                </div>
                <div id="search-results-container">
</div>

            </div>
        </div>
    </div>
</div>

      <div class="modal fade" id="markdownGuideModal" tabindex="-1" role="dialog" aria-labelledby="markdownGuideModalLabel" aria-hidden="true">
  <div class="modal-dialog modal-md">
    <div class="modal-content">
        <div class="modal-header">
          <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
          <h4 class="modal-title">Markdown Guide</h4>
        </div>
        <div class="modal-body">
            <h4>Emphasis</h4>
<pre>**<strong>bold</strong>**
*<em>italics</em>*
~~<strike>strikethrough</strike>~~</pre>
<h4>Headers</h4>
<pre># Big header
## Medium header
### Small header
#### Tiny header</pre>
<h4>Lists</h4>
<pre>* Generic list item
* Generic list item
* Generic list item

1. Numbered list item
2. Numbered list item
3. Numbered list item</pre>
<h4>Links</h4>
<pre>[Text to display](http://www.example.com)</pre>
<h4>Quotes</h4>
<pre>&gt; This is a quote.
&gt; It can span multiple lines!</pre>
<h4>Images</h4>
<p>CSS style available: <code>width, height, opacity</code></p>
<pre>![](http://www.example.com/image.jpg)
![](http://www.example.com/image.jpg | width: 200px)
![](http://www.example.com/image.jpg | height: 124px | width: 80px | opacity: 0.6)
</pre>
<h4>Tables</h4>
<pre>| Column 1 | Column 2 | Column 3 |
| -------- | -------- | -------- |
| John     | Doe      | Male     |
| Mary     | Smith    | Female   |

<em>Or without aligning the columns...</em>

| Column 1 | Column 2 | Column 3 |
| -------- | -------- | -------- |
| John | Doe | Male |
| Mary | Smith | Female |
</pre>
<h4>Displaying code</h4>
<pre>`var example = "hello!";`

<em>Or spanning multiple lines...</em>

```
var example = "hello!";
alert(example);
```</pre>
        </div>
    </div>
  </div>
</div>

      <script>
        (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
        (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
        m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
        })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

          ga('create',
            'UA-67152800-6',
            'auto', {
              userId: '14651'
            }
          );

        ga('send', 'pageview');

        $(document).ready(function() {
          ga(function(tracker) {
            var clientId = tracker.get('clientId');
            $('.ga-client-id').val(clientId);
          });
        });
      </script>
      
        <div id="clippyAssistant" data-id="14651" data-firstname="Maeva" data-batch-number="C#30" data-lastname="Galiano" data-slack-id="" data-is-staff="false" data-location="Holberton Virtual Campus, France" data-project-id="3384" data-location-white-label="false">
        <div class="chat-container" id="chat-container">
            <div class="chat-header" style="cursor: default;">
                <div>
                    <i id="resize-handle" class="fa fa-expand expand-icon"></i>
                    <i id="close-handle" class="fa fa-times expand-icon"></i>
                </div>

                <span class="chat-header-title">
                    <div class="mode-tabs">
                        <button class="mode-tab active" id="clippyModeAssistant">
                            <div class="mode-tab-content">
                                <img height="20" width="20" src="https://clippy.hbtn.io/static/client/images/dt.png" alt="Deep Thought" class="mode-tab-icon">
                                <span class="mode-tab-label">AI</span>
                            </div>
                        </button>
                        <button class="mode-tab" id="clippyModeConnectedUsers">
                            <div class="mode-tab-content">
                                <i class="fa fa-users"></i>
                                <span class="mode-tab-label">People</span>
                            </div>
                        </button>
                        <button class="mode-tab" id="clippyModeTour" style="display: none;">
                            <div class="mode-tab-content">
                                <i class="fa fa-magic"></i>
                                <span class="mode-tab-label">Tour</span>
                            </div>
                        </button>
                        <button class="mode-tab" id="clippyModeReport" style="display: none;">
                            <div class="mode-tab-content">
                                <i class="fa fa-flag"></i>
                                <span class="mode-tab-label">Report</span>
                            </div>
                        </button>
                    </div>
                </span>
                <div id="chat-controls-container-available">
                    <i class="fa fa-question-circle clippy-icon-header"></i>
                    <div class="toggle-container">
                        <label class="form-switch">
                            <input type="checkbox" id="chatUserHelpAvailable">
                            <i></i>
                        </label>
                    </div>
                </div>
            </div>
            <div id="peers-subtabs" class="peers-subtabs" style="display: none;">
                <button class="subtab active" id="myCohort">
                    C#30
                </button>
                <button class="subtab" id="peersOnProject">
                    Peers on project
                </button>
                <button class="subtab" id="happyToHelp">
                    Project finishers
                </button>
                <button class="subtab" id="staff">
                    Staff
                </button>
            </div>
            <div id="chatbox" class="chatbox">
                <div id="chat-messages" class="chat-messages"><div class="chat-message assistant"><p>Welcome to the chat! Type a message to get started.
</p></div></div>
                <div id="available-users" class="available-users" style="display: none;"></div>
            </div>
            <div id="chat-inputs">
                <div id="chat-input-container">
                    <textarea class="chat-textarea" id="chatUserInput" rows="1" placeholder="Message Clippy Assistant"></textarea>
                </div>
                <div id="chat-controls-container">
                    <div id="chat-controls-container-left">
                        <i class="fa fa-archive clippy-icon clippy-icon-border" id="chatUserArchiveDiscussion"></i>
                        
                    </div>
                    
                    <div id="chat-controls-container-right">
                        <i class="fa fa-arrow-down clippy-icon clippy-icon-border" id="scrollToBottomBtn"></i>
                        <i class="fa fa-arrow-up clippy-icon clippy-icon-background" id="chatUserSendMessage"></i>
                    </div>
                </div>
            </div>
            
            <div id="report-form" class="report-form" style="display: none;">
                <div class="report-type-container">
                    <label for="reportType" class="report-label">What type of issue are you reporting?</label>
                    <select id="reportType" class="report-type-select">
                        <option value="" disabled="" selected="">Select issue type...</option>
                        <option value="project">Project</option>
                        <option value="checker">Checker</option>
                        <option value="container">Container</option>
                        <option value="personal">Personal</option>
                        <option value="other">Other</option>
                    </select>
                </div>
                <div class="report-description-container">
                    <textarea id="reportDescription" class="report-description" placeholder="Describe the issue..."></textarea>
                </div>
                <div class="report-controls">
                    <button id="submitReport" class="submit-report">
                        <i class="fa fa-paper-plane"></i>
                        Submit Report
                    </button>
                </div>
            </div>
        </div>

        <div id="clippyDiv" href="#" style="display: block;">
            <img id="clippyImg" src="https://clippy.hbtn.io/static/client/images/clippy.png" draggable="false">
            <i id="closeIcon" class="fa fa-chevron-down"></i>
        </div></div>
<script type="module" src="https://clippy.hbtn.io/static/client/js/clippy/app.js"></script>
    


</body></html>
