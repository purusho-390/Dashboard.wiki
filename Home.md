# Material Category Workflow

## Material Category Creation

```mermaid
graph TD
  subgraph Material_Category_Workflow
    direction TB

    %% Material Category Creation %%
    subgraph Material_Category_Creation
      A1[Access Category Management] --> A2[Fill Category Details]
      A2 --> A3{Creation Confirmation}
      A3 --> A4[Assign Unique Internal ID]
      A3 --> A5[Set Creation Timestamp]
      A3 --> A6[Record Creating User]
      A3 --> A7{Post Creation}
      A7 --> A8[Category appears in listing, dropdown, filters]
      A7 --> A9[Can be used for material assignment immediately]
    end

    %% Rules and Restrictions %%
    subgraph Rules_and_Restrictions
      B1[Access Control: Only admins can create categories]
      B2[Regular users can view but not create/edit]
      B3[Usage Limitation: Categories cannot be deleted if linked to materials]
      B1 --> B2
      B2 --> B3
    end

    %% Update Material Category %%
    subgraph Update_Material_Category
      C1[Admin modifies category details]
      C1 --> C2[Changes reflect in all associated materials]
    end

    %% Delete Material Category %%
    subgraph Delete_Material_Category
      D1[Categories with no materials can be deleted]
      D2[System prevents deletion of linked categories]
      D1 --> D2
    end

    %% Connections between workflows %%
    Material_Category_Creation --> Rules_and_Restrictions
    Material_Category_Creation --> Update_Material_Category
    Material_Category_Creation --> Delete_Material_Category
  end

