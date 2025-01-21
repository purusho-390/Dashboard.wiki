graph TD
  %% User Authentication Workflows %%
  subgraph User_Authentication
    direction TB

    %% Admin Authentication %%
    subgraph Admin_Authentication
      AA1[Admin provides credentials: Email & Password] --> AA2[System validates admin credentials]
      AA2 --> AA3[System verifies admin privileges]
      AA3 --> AA4[Creates admin session]
      AA4 --> AA5[Loads admin permissions]
      AA5 --> AA6[Enables access to user management features]
    end

    %% User Authentication %%
    subgraph User_Authentication
      UA1[User provides credentials: Email & Password] --> UA2[System validates credentials]
      UA2 --> UA3{Security Checks}
      UA3 --> UA4[Verify account status: active/inactive]
      UA3 --> UA5[Check for account locks]
      UA3 --> UA6[Validate session information]
      UA3 --> UA7[Record login attempt]
      UA7 --> UA8[Creates new session]
      UA8 --> UA9[Sets authentication tokens]
      UA8 --> UA10[Records login timestamp]
      UA8 --> UA11[Initializes user context]
    end

    %% CSRF Protection %%
    subgraph CSRF_Protection
      CP1[System generates CSRF token upon session initialization] --> CP2[Token is unique per session]
      CP2 --> CP3[Token is stored in session data]
      CP3 --> CP4[Frontend requests CSRF token via /csrf/ endpoint]
      CP4 --> CP5[Backend validates session and returns token]
      CP5 --> CP6[Frontend stores token for subsequent requests]

      CP6 --> CP7{Request Validation}
      CP7 --> CP8[Token presence validated]
      CP7 --> CP9[Token matches session]
      CP7 --> CP10[Check token expiration]
      CP7 --> CP11[Prevents cross-site request forgery]

      CP11 --> CP12{Error Handling}
      CP12 --> CP13[Rejects request: 403 Forbidden]
      CP12 --> CP14[Logs error for security audit]
      CP12 --> CP15[Frontend redirects user to login page if needed]
    end

    %% Session Termination %%
    subgraph Session_Termination
      ST1[User/Admin initiates logout] --> ST2[System begins session termination]
      ST2 --> ST3[Invalidates current session]
      ST3 --> ST4[Clears authentication tokens]
      ST4 --> ST5[Updates last logout timestamp]
      ST5 --> ST6[Redirects to login page]
    end
  end
