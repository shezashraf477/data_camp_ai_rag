# Supabase Setup Guide

This guide details how to set up the Supabase project for NexusAI.

## 1. Create Project
1.  Go to [database.new](https://database.new) (Supabase Dashboard).
2.  Click **New Project**.
3.  Enter Name: `NexusAI`.
4.  Enter Database Password (Save this!).
5.  Select Region (closest to you).
6.  Click **Create new project**.

## 2. Enable Vector Extension
NexusAI uses `pgvector` for AI embeddings.
1.  Go to the **SQL Editor** (Icon on the left sidebar).
2.  Click **New Query**.
3.  Run the following command:
    ```sql
    create extension if not exists vector;
    ```
4.  Click **Run**.

## 3. Create Storage Bucket
We need a place to store uploaded files.
1.  Go to **Storage** (Icon on the left sidebar).
2.  Click **New Bucket**.
3.  Name: `documents`.
4.  Toggle **Public bucket** to `OFF` (Private).
5.  Click **Save**.

## 4. Get Credentials
We need these for our `.env` file.
1.  Go to **Project Settings** (Cog icon) -> **API**.
2.  Copy **Project URL**.
3.  Copy **anon public** key.

## 5. Database Schema (For later)
We will run this SQL later to create our tables, but here is the preview:

```sql
-- Documents Table
create table documents (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  storage_path text not null,
  created_at timestamptz default now()
);

-- Embeddings Table
create table document_chunks (
  id uuid primary key default gen_random_uuid(),
  document_id uuid references documents(id) on delete cascade,
  content text,
  embedding vector(1536) -- OpenAI embedding size
);
```
