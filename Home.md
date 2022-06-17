# Decentralized DNS(XNS)

<aside>
💡 Build a decentralized domain name system based on Xinfin blockchain to map human-readable names like **vitalik.xdc** to machine-readable addresses.

</aside>

## Description

The decentralized DNS is a distributed, open, and extensible naming system based on the Xinfin blockchain.

It’s job is to map human-readable names like ‘alice.xdc’ to machine-readable identifiers such as Xinfin Chain addresses, other cryptocurrency addresses, content hashes, and metadata. XNS also supports ‘reverse resolution’, making it possible to associate metadata such as canonical names or interface descriptions with Ethereum addresses.

Decentralized DNS has similar goals to DNS, the Internet’s Domain Name Service, but has significantly different architecture due to the capabilities and constraints provided by the Xinfin blockchain. Like DNS, decentralized DNS operates on a system of dot-separated hierarchical names called domains, with the owner of a domain having full control over subdomains.

Top-level domains, like ‘.xdc’ and ‘.test’, are owned by smart contracts called registrars, which specify rules governing the allocation of their subdomains. Anyone may, by following the rules imposed by these registrar contracts, obtain ownership of a domain for their own use. This also supports importing in DNS names already owned by the user for use on XNS.

---

## Features

1. Search for availability
2. Show available / Not available
3. If Domain Name is available proceed with registration (First Pay and then Register)
4. Feature of the domain name, It should be available for 1 year for registration / after 1 year the user needs to renew the domain name
5. If the users fails to renewal the domain name it gets put up for sale again after being suspended for 1 month.
6. We would enable payment through XDC or any XRC 20 Tokens.

---

## Architecture

https://www.notion.so/yodaplus/Decentralized-DNS-XNS-618b5660652a45f49d671b3d9e1f73dd#8ca35c498dc44a4f9727a7f3a3fa1636

---

## XNS Components

1. XNS Smart Contracts

[https://github.com/yodaplus/xns-contracts.git](https://github.com/yodaplus/xns-contracts.git)

1. XNS Subgraph

[https://github.com/yodaplus/xns-subgraph.git](https://github.com/yodaplus/xns-subgraph.git)

1. UI Component library

[https://github.com/yodaplus/ui.git](https://github.com/yodaplus/ui.git)

1. XNS App

[https://github.com/yodaplus/xns-app.git](https://github.com/yodaplus/xns-app.git)

---

<aside>
💡 We are following The Ava Name Services project as a reference for creating our project

</aside>

## To Run the Project

## Deploying the smart contracts

1. Clone the repo 

```bash
git clone https://github.com/yodaplus/xns-contracts.git
```

1. Deploy the Smart contracts

```bash
yarn deploy-apothem
```

<aside>
💡 The smart contracts have already been deployed for apothem. You can find the addresses in apothem.json file

</aside>

---

Deploying the Subgraph

1. Clone the repo

```bash
git clone https://github.com/yodaplus/xns-subgraph.git
```

1. Build and Deploy the subgraph

```bash
yarn setup-remote
```

Deploy Scripts

```jsx
"create-remote": "graph create --node https://graph-node-apothem.yodaplus.net:8020/ hansrajrami/erc721",
"remove-remote": "graph remove --node https://graph-node-apothem.yodaplus.net:8020/ hansrajrami/erc721",
"deploy-remote": "graph deploy --node https://graph-node-apothem.yodaplus.net:8020/ --ipfs https://graph-node-apothem.yodaplus.net:5001 hansrajrami/erc721"
```

<aside>
💡 If fresh contracts are deployed change the addresses in subgraph.yml file before deploying the subgraph.

</aside>

Deployed to [https://graph-node-apothem.yodaplus.net:8000/subgraphs/name/xnsdomains/xns-apothem/graphql](https://graph-node-apothem.yodaplus.net:8000/subgraphs/name/xnsdomains/xns-apothem/graphql)

Subgraph endpoints:
Queries (HTTP):     [https://graph-node-apothem.yodaplus.net:8000/subgraphs/name/xnsdomains/xns-apothem](https://graph-node-apothem.yodaplus.net:8000/subgraphs/name/xnsdomains/xns-apothem)
Subscriptions (WS): [https://graph-node-apothem.yodaplus.net:8001/subgraphs/name/xnsdomains/xns-apothem](https://graph-node-apothem.yodaplus.net:8001/subgraphs/name/xnsdomains/xns-apothem)

---

Running the dapp

1. Clone the repo

```bash
git clone https://github.com/yodaplus/xns-app.git
```

1. Install Dependencies

```bash
yarn
```

1. Run the dapp

```bash
yarn start
```

## Past Issues (Fixed)

[Issues with the Project](https://www.notion.so/Issues-with-the-Project-2a1db6cd52514099ab7b3acf329516a5) 

## Deployment

[http://yodaplus-xns-app.s3-website.ap-south-1.amazonaws.com](http://yodaplus-xns-app.s3-website.ap-south-1.amazonaws.com/)

1. Create a Bucket in AWS S3 console.
2. Upload build files/folders for **xns-app/dapp-changes** in bucket.

[https://github.com/yodaplus/xns-app.git](https://github.com/yodaplus/xns-app.git)

1. In Permissions, Disable Block Public Access settings.
2. In Permissions, Add bucket policy to make content available publicly

```jsx
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::Bucket-Name/*"
            ]
        }
    ]
}
```

  5. In Properties, Configure index document and error document to `index.html`

---

<aside>
💡 Example: Setting up a Static Website 
[https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html(https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html)

</aside>