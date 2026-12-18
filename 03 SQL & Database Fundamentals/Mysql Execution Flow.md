       MySQL Workbench
              |
              |
         SQL Query
              |
              v
       MySQL Server
              |
              v
        SQL Parser
              |
              v
      Semantic Analysis
              |
              v
          Optimizer
              |
              v
         Executor
              |
              v
       Storage Engine
              |
              v
         Disk / Memory



## Normal Create Statement
             CREATE TABLE
                   |
                   v
             MySQL Parser
                   |
                   v
          Syntax Validation
                   |
                   v
          Semantic Validation
                   |
                   v
             Data Dictionary
                   |
          ---------------------
          |                   |
      Table Metadata     Column Metadata
          |                   |
          ---------------------
                   |
                   v
             INFORMATION_SCHEMA

## Normal Select Statement
            SELECT Query
                |
                v
            MySQL Server
                |
                v
             Parser
                |
                v
            Validation
                |
                v
            Optimizer
                |
                v
            Executor
                |
                v
        InnoDB Storage Engine
                |
                v
        Buffer Pool / Disk
                |
                v
            Return Records