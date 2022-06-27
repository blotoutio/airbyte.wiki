Airbyte Connectors

This wiki page contains name and version of Airbyte connector which is in use by the production pipelines and is certified along with Blotout Release-v0.18.0.

Type | Name | Image Tag | Version | Mappings | Supported Sync Strategy
-- | -- | -- | -- | -- | --
Destination | S3-Parquet | blotout/destination-s3-parquet | 0.1.7 | No | Append/Overwrite/Dedup+History
Source | Shopify | blotout/source-shopify | 0.1.24 | Yes | Incremental/Full Refresh
Source | Xola | blotout/source-xola | 0.1.23 | Yes | Incremental/Full Refresh
Source | Facebook Marketing | airbyte/source-facebook-marketing | 0.2.44 | Yes | Incremental/Full Refresh
Source | Google Ads | blotout/source-google-ads | 0.1.14 | Yes | Incremental/Full Refresh
Source | MongoDb | airbyte/source-mongodb-v2 | 0.1.14 | No | Incremental/Full Refresh
Source | Mailgun ( custom ) | blotout/source-mailgun-singer | 0.1.2 | No | Incremental
Source | Stripe | airbyte/source-stripe | 0.1.14 |  No | Incremental/Full Refresh
Source | Klaviyo | airbyte/source-klaviyo | 0.1.2 | No | Full Refresh
Source | Postgres | airbyte/source-postgres | 0.3.7 | No | Incremental/Full Refresh
Source | MySQL | airbyte/source-mysql | 0.4.9 | No | Incremental/Full Refresh
Source | Active Campaign ( custom ) | blotout/source-active-campaign-singer | 0.1.6 | No | Incremental/Full Refresh
Source | TikTok Marketing ( custom ) | airbyte/source-tiktok-marketing | 0.1.9 | No | Incremental/Full Refresh

</div></b>

For more details on ELT Mappings for supported source connectors, you can visit https://github.com/blotoutio/elt-source-mapping repository.